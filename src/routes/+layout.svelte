<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';
	import Lenis from 'lenis';

	// Hapus atau komen import i18n jika belum siap digunakan
	// import { i18n } from '$lib/i18n'; 

	onMount(() => {
		const lenis = new Lenis({
			autoRaf: true,
			lerp: 0.1
		});
	});

	let { children } = $props();
</script>

<div class="min-h-screen bg-zinc-950 text-zinc-50 antialiased selection:bg-white selection:text-black">
	<main>
		{@render children()}
	</main>
</div>