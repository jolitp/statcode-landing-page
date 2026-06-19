<script lang="ts">
	import { Star, Quote } from '@lucide/svelte';

	const testimonials = [
		{
			name: 'Aluno de Engenharia',
			role: 'Graduação',
			rating: 5,
			text: 'As aulas de Estatística foram fundamentais para minha aprovação e para entender conceitos que eu tinha dificuldade há anos.',
			result: 'Aprovado na disciplina'
		},
		{
			name: 'Profissional de Dados',
			role: 'Analista',
			rating: 5,
			text: 'Aprendi Python e SQL aplicados a problemas reais. O conteúdo foi direto ao ponto e extremamente prático.',
			result: 'Promoção profissional'
		},
		{
			name: 'Pesquisadora',
			role: 'Mestrado',
			rating: 5,
			text: 'Recebi suporte estatístico para minha pesquisa e consegui finalizar as análises com muito mais confiança.',
			result: 'Pesquisa concluída'
		}
	];
</script>

<section id="testimonials" class="py-24 bg-muted/20">
	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Depoimentos
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Resultados que falam por si
			</h2>

			<p class="text-lg text-muted-foreground">
				Conheça algumas experiências de alunos, profissionais e pesquisadores que confiaram na StatCode.
			</p>
		</div>

		<div class="grid gap-8 lg:grid-cols-3">
			{#each testimonials as testimonial (testimonial.name)}
				<div
					class="group rounded-3xl border bg-card p-8 transition-all duration-300 hover:-translate-y-2 hover:border-primary/30 hover:shadow-xl"
				>
					<div class="mb-6 flex items-center justify-between">
						<div class="flex gap-1">
							{#each Array(testimonial.rating) as _, i (i)}
								<Star
									class="size-4 fill-primary text-primary"
								/>
							{/each}
						</div>

						<Quote class="size-8 text-primary/30" />
					</div>

					<p class="mb-6 leading-relaxed text-muted-foreground">
						"{testimonial.text}"
					</p>

					<div class="border-t pt-4">
						<div class="font-semibold">
							{testimonial.name}
						</div>

						<div class="text-sm text-muted-foreground">
							{testimonial.role}
						</div>

						<div
							class="mt-3 inline-flex rounded-full bg-primary/10 px-3 py-1 text-xs font-medium text-primary"
						>
							{testimonial.result}
						</div>
					</div>
				</div>
			{/each}
		</div>

		<!-- Estatísticas -->
		<div
			class="mt-16 grid gap-8 rounded-3xl border bg-card p-10 text-center md:grid-cols-4"
		>
			<div>
				<div class="text-4xl font-bold text-primary">100+</div>
				<div class="text-muted-foreground">
					Alunos atendidos
				</div>
			</div>

			<div>
				<div class="text-4xl font-bold text-primary">20+</div>
				<div class="text-muted-foreground">
					Projetos realizados
				</div>
			</div>

			<div>
				<div class="text-4xl font-bold text-primary">5★</div>
				<div class="text-muted-foreground">
					Satisfação média
				</div>
			</div>

			<div>
				<div class="text-4xl font-bold text-primary">4</div>
				<div class="text-muted-foreground">
					Áreas de atuação
				</div>
			</div>
		</div>
	</div>
</section>