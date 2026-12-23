<script lang="ts">
	let { src }: { src: string } = $props();
	const name = $derived(
		src
			.split('/')
			.pop()
			?.replace(/[?#].*$/, '')
			.replace(/\.[^.]+$/, '')
	);
</script>

<img
	{src}
	alt="{name} (jumping)"
	class="-left-0.001 pointer-events-none absolute -top-16 z-10 h-32 w-32 origin-bottom animate-jump-squish object-contain select-none"
/>
