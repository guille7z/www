<script lang="ts">
	import * as Card from '#lib/components/ui/card/index.js';
	import Jumping from '#lib/components/jumping.svelte';
	import yui from '#lib/assets/yui.png';

	type Project = {
	    name: string,
		icon?: string,
		description: string,
		link?: string
	}

	const projectList: Project[] = [
    	{
            name: "Novarum",
            description: '"Good enough" federated chat app.',
            link: "https://github.com/novarumsocial/novarum"
    	},
    	{
            name: "keygen.mp3",
            description: "'Keygen' Tracker music player built with Svelte.",
            link: "https://keygen.guille.zip"
    	},
    	{
            name: "ezmc",
            description: 'Easy-to-use TUI to manage Minecraft servers!',
            link: "https://github.com/guille7z/ezmc"
    	},
    	{
            name: "spacewar",
            description: 'A Rust clone of the 1962 game "Spacewar!"',
            link: "https://github.com/guille7z/spacewar"
    	},
	]
</script>

<div class="relative h-screen">
	<div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
		<Jumping src={yui}></Jumping>
		<Card.Root class="min-w-150">
			<Card.Header class="flex">
				<div class="mt-1 w-full text-center">
					<Card.Title class="flex flex-wrap justify-center text-3xl">
						<p class="text-glow">guille !!</p>
						<Card.Description class="mt-2 ml-2.5">(he/they)</Card.Description>
						<Card.Description class="mt-1.75 ml-1.5">
							<a
								href="https://github.com/guille7z"
								class="ml-2 transition-[filter] hover:drop-shadow-[0_0_10px_rgb(217_166_227/0.8)]"
								aria-label="github"
							>
								<svg
									class="inline-block size-5"
									viewBox="0 0 1024 1024"
									fill="none"
									xmlns="http://www.w3.org/2000/svg"
								>
									<path
										fill-rule="evenodd"
										clip-rule="evenodd"
										d="M8 0C3.58 0 0 3.58 0 8C0 11.54 2.29 14.53 5.47 15.59C5.87 15.66 6.02 15.42 6.02 15.21C6.02 15.02 6.01 14.39 6.01 13.72C4 14.09 3.48 13.23 3.32 12.78C3.23 12.55 2.84 11.84 2.5 11.65C2.22 11.5 1.82 11.13 2.49 11.12C3.12 11.11 3.57 11.7 3.72 11.94C4.44 13.15 5.59 12.81 6.05 12.6C6.12 12.08 6.33 11.73 6.56 11.53C4.78 11.33 2.92 10.64 2.92 7.58C2.92 6.71 3.23 5.99 3.74 5.43C3.66 5.23 3.38 4.41 3.82 3.31C3.82 3.31 4.49 3.1 6.02 4.13C6.66 3.95 7.34 3.86 8.02 3.86C8.7 3.86 9.38 3.95 10.02 4.13C11.55 3.09 12.22 3.31 12.22 3.31C12.66 4.41 12.38 5.23 12.3 5.43C12.81 5.99 13.12 6.7 13.12 7.58C13.12 10.65 11.25 11.33 9.47 11.53C9.76 11.78 10.01 12.26 10.01 13.01C10.01 14.08 10 14.94 10 15.21C10 15.42 10.15 15.67 10.55 15.59C13.71 14.53 16 11.53 16 8C16 3.58 12.42 0 8 0Z"
										transform="scale(64)"
										fill="currentColor"
									/>
								</svg>
							</a>
						</Card.Description>
						<Card.Description class="my-3 w-full">
							i do stuff sometimes!
							<section data-reveal="" class="mt-5 flex flex-col gap-4 border-t border-border pt-5" data-revealed="">
								<h2 class="text-sm font-semibold text-muted-foreground">stuff i've worked on...</h2>
								<ul class="flex flex-col">
								    {#each projectList as proj}
												<li>
													<a
														href="{proj.link}"
														target="_blank"
														rel="noopener"
														class="group -mx-3 flex items-baseline gap-4 rounded-lg px-3 py-3 transition-colors duration-150 ease-out hover:bg-secondary focus-visible:ring-2 focus-visible:ring-ring focus-visible:outline-none active:scale-[0.98]"
													>
														<span class="font-semibold">{proj.name}</span>
														<span class="truncate text-sm text-muted-foreground">
															{proj.description}
														</span>
														<svg
															width="1em"
															height="1em"
															class="ml-auto size-4 shrink-0 self-center text-muted-foreground transition-colors duration-150 group-hover:text-foreground"
															data-icon="ph:arrow-up-right"
														>
															<symbol id="ai:ph:arrow-up-right" viewBox="0 0 256 256">
																<path
																	fill="currentColor"
																	d="M200 64v104a8 8 0 0 1-16 0V83.31L69.66 197.66a8 8 0 0 1-11.32-11.32L172.69 72H88a8 8 0 0 1 0-16h104a8 8 0 0 1 8 8"
																></path>
															</symbol><use href="#ai:ph:arrow-up-right"></use>
														</svg>
													</a>
												</li>
									{/each}
								</ul>
							</section>
						</Card.Description>
					</Card.Title>
				</div>
			</Card.Header>
		</Card.Root>
	</div>
</div>
