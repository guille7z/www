<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import Snow from '#lib/components/snow.svelte';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Snow />
{@render children()}
