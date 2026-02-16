<script>
	import '$lib/styles/global_styles.css';
  import Header from '$lib/Header.svelte';
	import Footer from '$lib/Footer.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href="/images/favicon.ico"/>
	<title>Анна Шевченко, Бэкенд-разработчик</title>
</svelte:head>

<Header />
{@render children()}
<Footer />