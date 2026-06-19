<script lang="ts">
	import {
		GraduationCap,
		Briefcase,
		Building2,
		FlaskConical,
		ArrowRight
	} from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';

	const audiences = [
		{
			title: 'Estudantes',
			icon: GraduationCap,
			description:
				'Aulas particulares, reforço acadêmico, estatística aplicada e apoio em TCCs.',
			items: [
				'Graduação e Pós-Graduação',
				'Estatística',
				'TCC e Projetos',
				'Preparação para provas'
			],
			cta: 'Quero aprender'
		},
		{
			title: 'Profissionais',
			icon: Briefcase,
			description:
				'Capacitação em ferramentas e técnicas para análise de dados e IA.',
			items: [
				'Python',
				'SQL',
				'Data Science',
				'Machine Learning'
			],
			cta: 'Quero me capacitar'
		},
		{
			title: 'Empresas',
			icon: Building2,
			description:
				'Treinamentos corporativos e consultoria para tomada de decisão baseada em dados.',
			items: [
				'Treinamentos',
				'Dashboards',
				'Análise de Dados',
				'Consultoria'
			],
			cta: 'Quero uma consultoria'
		},
		{
			title: 'Pesquisadores',
			icon: FlaskConical,
			description:
				'Apoio metodológico e estatístico para pesquisas científicas.',
			items: [
				'Inferência Estatística',
				'Modelagem',
				'Publicações',
				'Análise Experimental'
			],
			cta: 'Preciso de suporte'
		}
	];
</script>

<section id="audience" class="py-24">
	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Quem Atendemos
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Soluções para cada etapa da sua
				<span class="text-primary">jornada profissional</span>
			</h2>

			<p class="text-lg text-muted-foreground">
				Da formação acadêmica à aplicação de inteligência artificial
				em projetos reais.
			</p>
		</div>

		<div class="grid gap-8 md:grid-cols-2">
			{#each audiences as audience (audience.title)}
				<div
					class="group rounded-3xl border bg-card p-8 transition-all duration-300 hover:-translate-y-2 hover:border-primary/30 hover:shadow-xl"
				>
					<div class="mb-6 flex items-center gap-4">
						<div
							class="flex size-14 items-center justify-center rounded-2xl bg-primary/10 text-primary"
						>
							<svelte:component
								this={audience.icon}
								class="size-7"
							/>
						</div>

						<div>
							<h3 class="text-2xl font-semibold">
								{audience.title}
							</h3>
						</div>
					</div>

					<p class="mb-6 text-muted-foreground">
						{audience.description}
					</p>

					<ul class="mb-8 space-y-3">
						{#each audience.items as item (item)}
							<li class="flex items-center gap-3">
								<div
									class="size-2 rounded-full bg-primary"
								/>
								<span>{item}</span>
							</li>
						{/each}
					</ul>

					<Button
						variant="outline"
						class="group-hover:border-primary group-hover:text-primary"
						onclick={() =>
							document
								.getElementById('contato')
								?.scrollIntoView({
									behavior: 'smooth'
								})}
					>
						{audience.cta}
						<ArrowRight class="ml-2 size-4" />
					</Button>
				</div>
			{/each}
		</div>
	</div>
</section>