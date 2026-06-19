<script lang="ts">
	import {
		GraduationCap,
		ChartColumn,
		Code,
		Brain,
		Users,
		Target
	} from '@lucide/svelte';

	const differentials = [
		{
			title: 'Aprendizado Personalizado',
			description:
				'Conteúdo adaptado ao seu nível de conhecimento e objetivos.',
			icon: GraduationCap
		},
		{
			title: 'Estatística Aplicada',
			description:
				'Mais do que fórmulas: interpretação, análise e tomada de decisão baseada em dados.',
			icon: ChartColumn
		},
		{
			title: 'Programação na Prática',
			description:
				'Python, R e SQL utilizados em situações reais do mercado.',
			icon: Code
		},
		{
			title: 'IA e Machine Learning',
			description:
				'Da teoria à implementação de modelos modernos de Inteligência Artificial.',
			icon: Brain
		},
		{
			title: 'Experiência Acadêmica e Profissional',
			description:
				'Conexão entre fundamentos científicos e aplicações corporativas.',
			icon: Users
		},
		{
			title: 'Foco em Resultados',
			description:
				'Objetivos claros, acompanhamento contínuo e evolução mensurável.',
			icon: Target
		}
	];
</script>

<section id="diferenciais" class="relative py-24">
	<div
		class="absolute inset-0 -z-10 bg-gradient-to-b from-background to-muted/20"
	/>

	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Por que escolher a StatCode?
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Diferenciais que transformam
				<span class="text-primary">aprendizado em resultados</span>
			</h2>

			<p class="text-lg text-muted-foreground">
				Unimos estatística, programação e inteligência artificial
				em uma abordagem prática, moderna e orientada a objetivos.
			</p>
		</div>

		<div class="grid gap-8 md:grid-cols-2 xl:grid-cols-3">
			{#each differentials as item (item.title)}
				<div
					class="group rounded-3xl border bg-card p-8 transition-all duration-300 hover:-translate-y-2 hover:border-primary/30 hover:shadow-xl"
				>
					<div
						class="mb-6 flex size-14 items-center justify-center rounded-2xl bg-primary/10 text-primary"
					>
						<svelte:component
							this={item.icon}
							class="size-7"
						/>
					</div>

					<h3 class="mb-3 text-xl font-semibold">
						{item.title}
					</h3>

					<p class="text-muted-foreground">
						{item.description}
					</p>
				</div>
			{/each}
		</div>

		<!-- Destaque -->
		<div
			class="mt-16 rounded-3xl border bg-card p-10 text-center"
		>
			<h3 class="mb-4 text-2xl font-bold">
				Da Estatística à Inteligência Artificial
			</h3>

			<p class="mx-auto max-w-3xl text-muted-foreground">
				A StatCode acompanha sua jornada completa:
				compreensão estatística, programação, ciência de dados,
				machine learning e aplicações modernas de IA.
			</p>
		</div>
	</div>
</section>