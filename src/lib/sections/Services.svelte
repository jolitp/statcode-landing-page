<script lang="ts">
	import {
		Database,
		Code,
		// Terminal,
		Brain,
		ChartColumn,
		// FileCode,
		Server
	} from '@lucide/svelte';

	const categories = [
		{
			title: 'Estatística',
			icon: ChartColumn,
			items: ['Probabilidade', 'Inferência', 'Modelagem', 'Análise de Dados']
		},
		{
			title: 'Programação',
			icon: Code,
			items: ['Python', 'R', 'SQL', 'Git']
		},
		{
			title: 'Ciência de Dados',
			icon: Database,
			items: ['Pandas', 'NumPy', 'Jupyter', 'Visualização']
		},
		{
			title: 'Machine Learning & IA',
			icon: Brain,
			items: ['Scikit-Learn', 'TensorFlow', 'PyTorch', 'LLMs']
		},
		{
			title: 'Infraestrutura',
			icon: Server,
			items: ['Linux', 'APIs', 'Backend', 'Cloud']
		}
	];
</script>

<section
	id="tecnologias"
	class="relative overflow-hidden py-24"
>
	<!-- decoração -->
	<div
		class="absolute inset-0 -z-10 bg-gradient-to-b from-background via-background to-muted/20"
	/>

	<div
		class="absolute left-0 top-0 h-96 w-96 rounded-full bg-primary/10 blur-3xl"
	/>

	<div
		class="absolute bottom-0 right-0 h-96 w-96 rounded-full bg-accent/10 blur-3xl"
	/>

	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Tecnologias e Ferramentas
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Conhecimento aplicado às tecnologias
				<span class="text-primary">mais relevantes do mercado</span>
			</h2>

			<p class="text-lg text-muted-foreground">
				Da estatística clássica à inteligência artificial moderna,
				trabalhamos com ferramentas amplamente utilizadas em
				projetos reais e no ambiente acadêmico.
			</p>
		</div>

		<div class="grid gap-8 md:grid-cols-2 xl:grid-cols-3">
			{#each categories as category (category.title)}
				<div
					class="group rounded-3xl border bg-card/80 p-8 backdrop-blur transition-all duration-300 hover:-translate-y-2 hover:border-primary/30 hover:shadow-xl"
				>
					<div class="mb-6 flex items-center gap-4">
						<div
							class="flex size-14 items-center justify-center rounded-2xl bg-primary/10 text-primary"
						>
							<svelte:component
								this={category.icon}
								class="size-7"
							/>
						</div>

						<h3 class="text-xl font-semibold">
							{category.title}
						</h3>
					</div>

					<div class="flex flex-wrap gap-3">
						{#each category.items as item (item)}
							<span
								class="rounded-full border border-border bg-muted/40 px-4 py-2 text-sm transition-colors group-hover:border-primary/20"
							>
								{item}
							</span>
						{/each}
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>