<script>
	import favicon from '#lib/assets/pocketPlanner.png';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import '../app.css'
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@200..700&display=swap" rel="stylesheet">

	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=Belanosima:wght@400;600;700&family=Oswald:wght@200..700&display=swap" rel="stylesheet">

	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400..700&display=swap" rel="stylesheet">
</svelte:head>

<header>
	<ul>
		<li aria-current={page.url.pathname === '/' ? 'page' : undefined}>
			<a href={resolve('/')}>List</a>
		</li>
		<li aria-current={page.url.pathname === '/notes' ? 'page' : undefined}>
			<a href={resolve('/notes')}>Notes</a>
		</li>
	</ul>
</header>

{@render children()}
