<script lang="ts">
	import { createEventDispatcher } from 'svelte';
    // Icons
	import { EyeOutline, EyeSlashOutline } from "flowbite-svelte-icons";

	const dispatch = createEventDispatcher();
	export let type: string = 'text';
	export let placeholder: string = '';
	export let value: string = '';
	export let className: string = '';
	export let showToggle: boolean = false;


	let showPassword = false;

</script>

<div class="relative w-full">
	<input
		type={showToggle ? (showPassword ? 'text' : 'password') : type}
		placeholder={placeholder}
		bind:value
		class={className}
		on:input={(e) => dispatch('input', e)}
		required
		style="outline: none; box-shadow: none;"
	/>
	{#if showToggle}
		<button type="button" class="absolute right-3 top-1/2 -translate-y-1/2 focus:outline-none" on:click={() => showPassword = !showPassword} tabindex="-1">
			{#if showPassword}
				<EyeOutline class="shrink-0 h-6 w-6 text-gray-600" />
			{:else}
				<EyeSlashOutline class="shrink-0 h-6 w-6 text-gray-600" />
			{/if}
		</button>
	{/if}
</div>

<style>
input {
	padding: 8px 40px 8px 14px;
	border-radius: 8px;
	border: 1px solid #ccc;
	width: 100%;
	box-sizing: border-box;
	outline: none;
}
input:focus {
	border-color: #505050 ;
	box-shadow: 0 0 0 2px #bbf7d0 ;
	outline: none ;
}
</style>
