<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';
	import Lenis from 'lenis';
	import { i18n } from '$lib/i18n'; // Hasil generate paraglide
	import { ParaglideJS } from '@itads/paraglide-sveltekit';

	/**
	 * Inisialisasi Lenis untuk efek scroll yang mewah.
	 * Prinsip: KISS - Setup sederhana untuk User Experience maksimal.
	 */
	onMount(() => {
		const lenis = new Lenis({
			autoRaf: true,
			lerp: 0.1 // Kehalusan scroll
		});
	});

	let { children } = $props();
</script>

<ParaglideJS {i18n}>
	<div class="min-h-screen bg-zinc-950 text-zinc-50 antialiased selection:bg-white selection:text-black">
		<main>
			{@render children()}
		</main>
	</div>
</ParaglideJS>