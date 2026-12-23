<script lang="ts">
	import Particles, { initParticlesEngine } from '@tsparticles/svelte';
	import { loadSnowPreset } from '@tsparticles/preset-snow';

	const options = {
		preset: 'snow',
		fpsLimit: 60,
		background: { color: 'transparent' },
		particles: {
			number: { value: 120, density: { enable: true } },
			paint: { fill: { color: { value: '#eaf2ff' } } },
			size: { value: 1 },
			opacity: {
				value: { min: 0.25, max: 0.65 },
				animation: { enable: true, speed: 0.5, startValue: 'random' as const }
			},
			move: { speed: 1, angle: { value: 0, offset: -10 } },
			wobble: { distance: 8, speed: { angle: 2, move: 4 } }
		}
	};

	const ready = initParticlesEngine(loadSnowPreset);
</script>

<div class="pointer-events-none fixed inset-0 -z-10" aria-hidden="true">
	{#await ready then}
		<Particles id="snow" {options} class="size-full blur-[0.7px]" />
	{/await}
</div>
