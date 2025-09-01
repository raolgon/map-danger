<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- Simple layout without header - let pages handle their own layout -->
<div class="w-full h-screen bg-base-100">
	{@render children?.()}
</div>
