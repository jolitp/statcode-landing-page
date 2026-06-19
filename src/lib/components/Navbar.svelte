<script lang="ts">
	import ThemeToggle from './ThemeToggle.svelte';
</script>

<nav
	class="sticky top-0 z-50 border-b bg-background/80 backdrop-blur"
>
	<div
		class="container mx-auto flex h-16 items-center justify-between px-6"
	>
		<div style="background-color: white; border-radius: 12px; padding: 4px">
			<img
				src="/logo.svg"
				alt="StatCode"
				class="h-10 w-auto"
			/>
		</div>

		<div class="font-bold text-xl">
			<span class="text-primary">Stat</span>Code
		</div>

		<div class="flex items-center gap-4">
			<ThemeToggle />
		</div>
	</div>
</nav>