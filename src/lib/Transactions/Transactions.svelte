<script>
	import { getLeagueTransactions, getLeagueTeamManagers, loadPlayers, waitForAll } from '$lib/utils/helper';
	import LinearProgress from '@smui/linear-progress';
	import { onMount } from 'svelte';
	import TradeTransaction from './TradeTransaction.svelte';
	import WaiverTransaction from './WaiverTransaction.svelte';

	let loading = true;
	let slow = false;     // still loading after SLOW_MS: say so, and offer the full page
	let failed = false;   // Sleeper or the player list didn't come back
	let players;
	let transactions;
    let leagueTeamManagers;
	const SLOW_MS = 10000;

	onMount(async () => {
		const timer = setTimeout(() => { if (loading) slow = true; }, SLOW_MS);
		let transactionsData, playersData, leagueTeamManagersData;
		try {
			[transactionsData, playersData, leagueTeamManagersData] = await waitForAll(getLeagueTransactions(true),loadPlayers(null), getLeagueTeamManagers());
			players = playersData.players;
			transactions = transactionsData.transactions;
			leagueTeamManagers = leagueTeamManagersData;
			loading = false;
			clearTimeout(timer);
		} catch (e) {
			console.error('Transactions failed to load', e);
			clearTimeout(timer);
			loading = false;
			failed = true;
			return;
		}

		if(transactionsData.stale) {
			const newTransactions = await getLeagueTransactions(true, true);
			transactions = newTransactions.transactions;
		}

		if(playersData.stale) {
			const newPlayersData = await loadPlayers(true);
			players = newPlayersData.players;
		}
	})
</script>

<style>
	.transactions {
		position: relative;
		width: 100%;
		z-index: 1;
	}

	p {
		text-align: center;
	}

	h5 {
		text-align: center;
		margin: 10px auto 16px;
	}

	.more {
		margin: 0.6em 0 1.4em;
	}

	.link {
		display: inline-block;
		padding: 10px 20px;
		color: #3498db;
		font-weight: 600;
	}

	.link:hover {
		color: #5dade2;
	}

	.status {
		margin: 1.2em 1em 0.6em;
		line-height: 1.45;
	}

	.status a {
		color: #3498db;
	}

	.nothingYet {
		margin: 5em 0;
	}
</style>

<div class="transactions">
	{#if failed}
		<p class="status">Recent trades and waiver moves didn't load from Sleeper. <a href="/transactions">Open the Transactions page</a> or try again in a minute.</p>
	{:else if loading}
		<p class="status" aria-live="polite">{slow ? 'Still loading trades and waiver moves. The player list is a big download on a slow connection.' : 'Loading trades and waiver moves…'}</p>
		<LinearProgress indeterminate />
		{#if slow}<p class="status"><a href="/transactions">Open the Transactions page instead</a></p>{/if}
	{:else}
		<!-- waiver -->
		{#if transactions.waivers.length}
			<h5>Recent Waiver Moves</h5>
			{#each transactions.waivers as transaction }
				<WaiverTransaction {players} {transaction} {leagueTeamManagers} />
			{/each}

			<p class="more"><a href="/transactions?show=waiver&query=&page=1" class="link">Every waiver move</a></p>
		{:else}
			<p class="nothingYet">No waiver moves have been made yet...</p>
		{/if}

		{#if transactions.waivers.length && transactions.trades.length}
			<br />
		{/if}

		<!-- trades -->
		{#if transactions.trades.length}
			<h5>Recent Trades</h5>
			{#each transactions.trades as transaction }
				<TradeTransaction {players} {transaction} {leagueTeamManagers} />
			{/each}

			<p class="more"><a href="/transactions?show=trade&query=&page=1" class="link">Every trade</a></p>
		{:else}
			<p class="nothingYet">No trades have been made yet...</p>
		{/if}
	{/if}
</div>