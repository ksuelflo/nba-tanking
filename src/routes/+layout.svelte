<script>
	let { children } = $props();
</script>

<svelte:head>
	<!-- Blank tab icon (empty data URL stops the browser requesting /favicon.ico) -->
	<link rel="icon" href="data:," />
</svelte:head>

{@render children()}
