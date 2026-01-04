
<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { isAuthenticated } from '$lib/stores/auth';
	import Sidebar from '$lib/components/Sidebar.svelte';
	import LoginPage from '../routes/login/+page.svelte';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

{#if $isAuthenticated}
	<div style="display: flex; min-height: 100vh;">
		<Sidebar />
		<main style="flex: 1; margin-left: 200px; padding: 32px;">
			{@render children()}
		</main>
	</div>
{:else}
	<LoginPage />
{/if}
