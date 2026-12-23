<script lang="ts">
	import Particles, { initParticlesEngine } from '@tsparticles/svelte';
	import { loadSnowPreset } from '@tsparticles/preset-snow';
	import type { ISourceOptions } from '@tsparticles/engine';
	import { onMount } from 'svelte';

	let { class: className = '' }: { class?: string } = $props();

	let ready = $state(false);
	let options = $state<ISourceOptions | null>(null);

	let initPromise: Promise<void> | undefined;
	function initSnow() {
		initPromise ??= initParticlesEngine(async (engine) => {
			await loadSnowPreset(engine);
		}).catch((error) => {
			initPromise = undefined;
			throw error;
		});
		return initPromise;
	}

	function snowOptions(reducedMotion: boolean): ISourceOptions {
		return {
			preset: 'snow',
			detectRetina: true,
			fpsLimit: reducedMotion ? 1 : 60,
			pauseOnBlur: true,
			pauseOnOutsideViewport: true,
			background: { color: { value: 'transparent' } },
			particles: {
				number: {
					value: 120,
					density: { enable: true, width: 1920, height: 1080 }
				},
				paint: { color: { value: '#eaf2ff' } },
				shape: { type: 'circle' },
				size: { value: 1 },
				opacity: {
					value: { min: 0.25, max: 0.65 },
					animation: {
						enable: !reducedMotion,
						speed: 0.5,
						sync: false,
						mode: 'auto',
						startValue: 'random'
					}
				},
				move: {
					enable: true,
					direction: 'bottom',
					speed: reducedMotion ? 0 : 1,
					straight: false,
					angle: { value: 0, offset: -10 },
					outModes: { default: 'out' }
				},
				wobble: {
					enable: !reducedMotion,
					distance: 8,
					speed: { angle: 2, move: 4 }
				}
			}
		};
	}

	onMount(async () => {
		options = snowOptions(matchMedia('(prefers-reduced-motion: reduce)').matches);
		await initSnow();
		ready = true;
	});
</script>

<div
	class={['pointer-events-none fixed inset-0 -z-10', className]}
	aria-hidden="true"
	data-slot="snow"
>
	{#if ready && options}
		<Particles id="snow" {options} class="size-full blur-[0.7px]" />
	{/if}
</div>
