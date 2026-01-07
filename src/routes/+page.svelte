<script lang="ts">
	import { fade, fly } from 'svelte/transition';
</script>

<section class="relative flex min-h-screen flex-col justify-center overflow-hidden px-6 lg:px-24">
	<div 
		class="pointer-events-none absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 select-none text-[20vw] font-black opacity-[0.03] tracking-tighter"
	>
		EXPLORE
	</div>

	<div class="relative z-10 max-w-5xl">
		<p 
			in:fly={{ y: 20, duration: 800, delay: 200 }}
			class="mb-6 font-mono text-sm uppercase tracking-widest text-zinc-500"
		>
			Available for projects — 2026
		</p>

		<h1 
			in:fly={{ y: 30, duration: 1000, delay: 400 }}
			class="text-5xl font-medium leading-[1.1] tracking-tight md:text-7xl lg:text-8xl"
		>
			I turn <span class="text-zinc-400 italic">complex problems</span> <br /> 
			into <span class="text-white">simple software.</span>
		</h1>

		<p 
			in:fade={{ duration: 1000, delay: 800 }}
			class="mt-10 max-w-xl text-lg leading-relaxed text-zinc-400 md:text-xl"
		>
			Crafting seamless digital experiences through code and mathematical exploration. 
			From full-stack systems like <span class="text-zinc-200">jokka-web</span> to 
			numerical simulations.
		</p>
	</div>
</section>