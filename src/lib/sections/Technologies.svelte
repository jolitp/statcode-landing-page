<script lang="ts">
	const categories = [
		{
			title: 'Linguagens',
			description: 'Base para desenvolvimento e análise de dados',
			techs: [
				{
					name: 'Python',
					icon: 'devicon-python-plain'
				},
				{
					name: 'R',
					icon: 'devicon-rstudio-plain'
				},
				{
					name: 'SQL',
					icon: 'devicon-azuresqldatabase-plain'
				}
			]
		},
		{
			title: 'Data Science',
			description: 'Ferramentas para manipulação e análise de dados',
			techs: [
				{
					name: 'Pandas',
					icon: 'devicon-pandas-original'
				},
				{
					name: 'NumPy',
					icon: 'devicon-numpy-original'
				},
				{
					name: 'Jupyter',
					icon: 'devicon-jupyter-plain'
				}
			]
		},
		{
			title: 'Machine Learning & IA',
			description: 'Modelagem preditiva e inteligência artificial',
			techs: [
				{
					name: 'Scikit-Learn',
					icon: 'devicon-scikitlearn-plain'
				},
				{
					name: 'TensorFlow',
					icon: 'devicon-tensorflow-original'
				},
				{
					name: 'PyTorch',
					icon: 'devicon-pytorch-original'
				}
			]
		},
		{
			title: 'Ferramentas',
			description: 'Infraestrutura e produtividade',
			techs: [
				{
					name: 'Git',
					icon: 'devicon-git-plain'
				},
				{
					name: 'Linux',
					icon: 'devicon-linux-plain'
				},
				{
					name: 'GitHub',
					icon: 'devicon-github-original'
				}
			]
		}
	];
</script>

<section id="tecnologias" class="relative py-24">
	<!-- Background -->
	<div
		class="absolute inset-0 -z-10 bg-gradient-to-b from-background via-background to-muted/20"
	/>

	<div
		class="absolute left-0 top-0 -z-10 h-96 w-96 rounded-full bg-primary/10 blur-3xl"
	/>

	<div
		class="absolute bottom-0 right-0 -z-10 h-96 w-96 rounded-full bg-primary/10 blur-3xl"
	/>

	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Tecnologias e Ferramentas
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Tecnologia utilizada em
				<span class="text-primary">projetos reais</span>
			</h2>

			<p class="text-lg text-muted-foreground">
				Utilizamos ferramentas amplamente adotadas pelo mercado,
				academia e indústria para análise de dados, automação,
				machine learning e inteligência artificial.
			</p>
		</div>

		<div class="grid grid-cols-2 gap-8">
			{#each categories as category (category.title)}
				<div
					class="rounded-3xl border bg-card p-8 shadow-sm transition-all hover:shadow-lg"
				>
					<div class="mb-8">
						<h3 class="mb-2 text-2xl font-semibold">
							{category.title}
						</h3>

						<p class="text-muted-foreground">
							{category.description}
						</p>
					</div>

					<div
						class="grid grid-cols-2 gap-6 sm:grid-cols-3 lg:grid-cols-6"
					>
						{#each category.techs as tech (tech.name)}
							<div
								class="group flex flex-col items-center gap-4 rounded-2xl border border-border/50 bg-background p-6 transition-all duration-300 hover:-translate-y-1 hover:border-primary/30 hover:bg-primary/5"
							>
								<i
									class={`${tech.icon} colored text-5xl transition-transform duration-300 group-hover:scale-110`}
								/>

								<span
									class="text-center text-sm font-medium"
								>
									{tech.name}
								</span>
							</div>
						{/each}
					</div>
				</div>
			{/each}
		</div>

		<!-- Destaque -->
		<div
			class="mt-16 rounded-3xl border bg-gradient-to-r from-primary/10 via-primary/5 to-transparent p-8 text-center"
		>
			<h3 class="mb-3 text-2xl font-bold">
				Da Estatística à Inteligência Artificial
			</h3>

			<p class="mx-auto max-w-3xl text-muted-foreground">
				A StatCode combina fundamentos estatísticos,
				programação e tecnologias modernas para oferecer
				uma formação completa e soluções orientadas por dados.
			</p>
		</div>
	</div>
</section>