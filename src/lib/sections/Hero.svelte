<script lang="ts">
	import { Button } from '$lib/components/ui/button';

	const slides = [
		{
			title: 'Estatística',
			description: 'Aulas e consultoria em Estatística Aplicada.'
		},
		{
			title: 'Programação',
			description: 'Python, R, SQL e automação.'
		},
		{
			title: 'Ciência de Dados',
			description: 'Análise de dados e Machine Learning.'
		},
		{
			title: 'Inteligência Artificial',
			description: 'LLMs, Agentes e IA Generativa.'
		}
	];

	let current = 0;

	setInterval(() => {
		current = (current + 1) % slides.length;
	}, 5000);

	function goTo(id: string) {
		document.getElementById(id)?.scrollIntoView({
			behavior: 'smooth'
		});
	}
</script>

<section class="min-h-screen flex items-center justify-center">
	<div class="container mx-auto px-6 text-center">
		<h1 class="text-6xl font-bold mb-6">
			StatCode
		</h1>

		<p class="text-2xl text-muted-foreground mb-12">
			Estatística, Programação, Ciência de Dados e Inteligência Artificial
		</p>

		<div class="border rounded-xl p-10 mb-10 max-w-4xl mx-auto hero-gradient">
			<h2 class="text-4xl font-bold mb-4">
				{slides[current].title}
			</h2>

			<p class="text-lg text-muted-foreground">
				{slides[current].description}
			</p>
		</div>

		<div class="flex gap-4 justify-center flex-wrap">
			<Button onclick={() => goTo('estatistica')}>
				Estatística
			</Button>

			<Button onclick={() => goTo('programacao')}>
				Programação
			</Button>

			<Button onclick={() => goTo('datascience')}>
				Data Science
			</Button>

			<Button onclick={() => goTo('ia')}>
				IA
			</Button>
		</div>
	</div>
</section>