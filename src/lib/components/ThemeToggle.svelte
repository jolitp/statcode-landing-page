<script lang="ts">
	import { Sun, Moon } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';

	let isDark = $state(false);

	function updateTheme(dark: boolean) {
		document.documentElement.classList.toggle('dark', dark);
		localStorage.setItem('theme', dark ? 'dark' : 'light');
		isDark = dark;
	}

	function toggleTheme() {
		updateTheme(!isDark);
	}

	$effect(() => {
		const savedTheme = localStorage.getItem('theme');

		if (savedTheme) {
			updateTheme(savedTheme === 'dark');
			return;
		}

		const prefersDark = window.matchMedia(
			'(prefers-color-scheme: dark)'
		).matches;

		updateTheme(prefersDark);
	});
</script>

<Button
	variant="outline"
	size="icon"
	onclick={toggleTheme}
	aria-label="Alternar tema"
>
	{#if isDark}
		<Sun class="size-5" />
	{:else}
		<Moon class="size-5" />
	{/if}
</Button>