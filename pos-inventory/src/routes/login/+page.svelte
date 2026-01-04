<script lang="ts">
	import { isAuthenticated } from '$lib/stores/auth';
    import Inputs from '$lib/components/Inputs.svelte';

	let username = '';
	let password = '';

	function handleLogin() {
		// Simulate login (replace with real API call)
		if (username === 'admin' && password === 'admin') {
			isAuthenticated.set(true);
		} else {
			alert('Invalid credentials');
		}
	}
</script>

<main class="flex justify-center items-center min-h-screen bg-gradient-to-br from-green-50 to-green-200 mx-2">
	<form class="shadow-lg rounded-2xl w-full max-w-md flex flex-col justify-center items-center space-y-7 bg-white py-10 px-6 border border-green-200" on:submit={handleLogin} autocomplete="on">
		<div class="flex flex-col items-center space-y-2 mb-2">
			<img src="/favicon.svg" alt="Paong's Binalot Logo" class="w-16 h-16 rounded-full shadow" />
			<h2 class="text-3xl font-bold text-gray-900 tracking-wide text-center font-serif">Paong's Binalot</h2>
			<span class="text-sm text-gray-900 font-sans">Restaurant POS Login</span>
		</div>
		<div class="flex flex-col space-y-1 w-full">
			<label for="email" class="font-medium text-gray-900">Username</label>
			<Inputs type="text" placeholder="Enter your username" bind:value={username} className="border border-green-300 focus:border-green-500 focus:ring-2 focus:ring-green-200" />
		</div>
		<div class="flex flex-col space-y-1 w-full">
			<label for="password" class="font-medium text-gray-900">Password</label>
			<Inputs type="password" placeholder="Enter your password" bind:value={password} className="border border-green-300 focus:border-green-500 focus:ring-2 focus:ring-green-200" showToggle={true} />
		</div>
		<div class="w-full pt-2">
			<button type="submit" class="shadow-md bg-green-600 hover:bg-green-700 w-full text-white py-2 px-4 rounded-lg font-semibold text-lg tracking-wide transition focus:outline-none focus:ring-2 focus:ring-green-300">Log In</button>
		</div>
		<div class="w-full flex justify-center pt-2">
			<span class="text-xs text-gray-500">© {new Date().getFullYear()} Paong's Binalot</span>
		</div>
	</form>
</main>