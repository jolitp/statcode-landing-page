<script lang="ts">
	import * as Accordion from '$lib/components/ui/accordion';

	const faqs = [
		{
			question: 'As aulas são presenciais ou online?',
			answer:
				'As aulas são realizadas online, permitindo atendimento para alunos e profissionais de qualquer região. Em casos específicos, podem ser avaliadas outras modalidades.'
		},
		{
			question: 'Vocês atendem apenas estudantes?',
			answer:
				'Não. Atendemos estudantes, profissionais, pesquisadores e empresas que buscam capacitação, consultoria ou apoio em projetos.'
		},
		{
			question: 'Quais áreas vocês cobrem?',
			answer:
				'Atuamos em Estatística, Programação, Ciência de Dados, Machine Learning e Inteligência Artificial.'
		},
		{
			question: 'As aulas são personalizadas?',
			answer:
				'Sim. O conteúdo é adaptado ao nível de conhecimento, objetivos e necessidades de cada aluno ou equipe.'
		},
		{
			question: 'Vocês auxiliam em TCC, dissertações e pesquisas?',
			answer:
				'Sim. Oferecemos suporte metodológico, análise estatística, interpretação de resultados e orientação em pesquisas acadêmicas.'
		},
		{
			question: 'Quais linguagens e ferramentas são utilizadas?',
			answer:
				'Principalmente Python, R, SQL, Pandas, NumPy, Scikit-Learn, TensorFlow, PyTorch, Jupyter e ferramentas relacionadas à análise de dados.'
		},
		{
			question: 'Vocês oferecem consultoria para empresas?',
			answer:
				'Sim. Desenvolvemos treinamentos, análises, dashboards e soluções baseadas em dados para apoiar a tomada de decisão.'
		},
		{
			question: 'Como posso solicitar um orçamento?',
			answer:
				'Basta preencher o formulário de contato ou entrar em contato pelo WhatsApp. Retornaremos com uma proposta adequada às suas necessidades.'
		}
	];
</script>

<section id="faq" class="py-24">
	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Perguntas Frequentes
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Tire suas dúvidas
			</h2>

			<p class="text-lg text-muted-foreground">
				Respostas para as perguntas mais comuns sobre nossos
				serviços, aulas e consultorias.
			</p>
		</div>

		<div class="mx-auto max-w-4xl">
			<Accordion.Root
				type="single"
				collapsible
				class="space-y-4"
			>
				{#each faqs as faq (faq.question)}
					<Accordion.Item
						value={faq.question}
						class="rounded-2xl border bg-card px-6"
					>
						<Accordion.Trigger
							class="py-6 text-left text-lg font-medium hover:no-underline"
						>
							{faq.question}
						</Accordion.Trigger>

						<Accordion.Content
							class="pb-6 text-muted-foreground"
						>
							{faq.answer}
						</Accordion.Content>
					</Accordion.Item>
				{/each}
			</Accordion.Root>
		</div>

		<!-- CTA -->
		<div
			class="mx-auto mt-16 max-w-3xl rounded-3xl border bg-card p-10 text-center"
		>
			<h3 class="mb-4 text-2xl font-bold">
				Não encontrou sua resposta?
			</h3>

			<p class="mb-6 text-muted-foreground">
				Entre em contato e teremos prazer em esclarecer suas dúvidas.
			</p>

			<a
				href="#contato"
				class="inline-flex items-center rounded-xl bg-primary px-6 py-3 font-medium text-primary-foreground transition hover:opacity-90"
			>
				Falar com a StatCode
			</a>
		</div>
	</div>
</section>