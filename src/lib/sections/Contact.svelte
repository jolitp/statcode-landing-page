<script lang="ts">
	import {
		Mail,
		MessageCircle,
		MapPin,
		Clock
	} from '@lucide/svelte';

	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import { Textarea } from '$lib/components/ui/textarea';
	import { Label } from '$lib/components/ui/label';
</script>

<section
	id="contato"
	class="relative py-24"
>
	<div
		class="absolute inset-0 -z-10 bg-gradient-to-b from-background to-muted/20"
	/>

	<div class="container mx-auto px-6">
		<div class="mx-auto mb-16 max-w-3xl text-center">
			<div
				class="mb-4 inline-flex rounded-full border border-primary/20 bg-primary/10 px-4 py-2 text-sm font-medium text-primary"
			>
				Entre em Contato
			</div>

			<h2 class="mb-6 text-4xl font-bold md:text-5xl">
				Vamos transformar seus dados em
				<span class="text-primary">conhecimento</span>
			</h2>

			<p class="text-lg text-muted-foreground">
				Seja para aulas, treinamentos, consultoria ou projetos,
				estamos prontos para ajudar.
			</p>
		</div>

		<div class="grid gap-10 lg:grid-cols-2">
			<!-- Informações -->
			<div
				class="rounded-3xl border bg-card p-8"
			>
				<h3 class="mb-6 text-2xl font-bold">
					Fale com a StatCode
				</h3>

				<p class="mb-8 text-muted-foreground">
					Conte-nos um pouco sobre sua necessidade.
					Responderemos o mais breve possível.
				</p>

				<div class="space-y-6">
					<div class="flex items-start gap-4">
						<div
							class="flex size-12 items-center justify-center rounded-xl bg-primary/10 text-primary"
						>
							<Mail class="size-5" />
						</div>

						<div>
							<h4 class="font-semibold">
								E-mail
							</h4>

							<p class="text-muted-foreground">
								contato@statcode.com.br
							</p>
						</div>
					</div>

					<div class="flex items-start gap-4">
						<div
							class="flex size-12 items-center justify-center rounded-xl bg-primary/10 text-primary"
						>
							<MessageCircle class="size-5" />
						</div>

						<div>
							<h4 class="font-semibold">
								WhatsApp
							</h4>

							<p class="text-muted-foreground">
								(XX) XXXXX-XXXX
							</p>
						</div>
					</div>

					<div class="flex items-start gap-4">
						<div
							class="flex size-12 items-center justify-center rounded-xl bg-primary/10 text-primary"
						>
							<MapPin class="size-5" />
						</div>

						<div>
							<h4 class="font-semibold">
								Localização
							</h4>

							<p class="text-muted-foreground">
								Boituva - SP, Brasil
							</p>
						</div>
					</div>

					<div class="flex items-start gap-4">
						<div
							class="flex size-12 items-center justify-center rounded-xl bg-primary/10 text-primary"
						>
							<Clock class="size-5" />
						</div>

						<div>
							<h4 class="font-semibold">
								Horário de Atendimento
							</h4>

							<p class="text-muted-foreground">
								Segunda a Sexta
							</p>

							<p class="text-muted-foreground">
								08h às 18h
							</p>
						</div>
					</div>
				</div>

				<div
					class="mt-8 rounded-2xl bg-primary/5 p-6"
				>
					<p class="text-sm text-muted-foreground">
						💡 Respondemos normalmente em até
						<strong class="text-foreground">
							24 horas úteis
						</strong>.
					</p>
				</div>
			</div>

			<!-- Formulário -->
			<div
				class="rounded-3xl border bg-card p-8"
			>
				<form class="space-y-6">
					<div class="space-y-2">
						<Label for="nome">
							Nome
						</Label>

						<Input
							id="nome"
							placeholder="Seu nome"
						/>
					</div>

					<div class="space-y-2">
						<Label for="email">
							E-mail
						</Label>

						<Input
							id="email"
							type="email"
							placeholder="voce@email.com"
						/>
					</div>

					<div class="space-y-2">
						<Label for="telefone">
							Telefone
						</Label>

						<Input
							id="telefone"
							placeholder="(11) 99999-9999"
						/>
					</div>

					<div class="space-y-2">
						<Label for="servico">
							Serviço de Interesse
						</Label>

						<Input
							id="servico"
							placeholder="Ex: Estatística, Python, IA..."
						/>
					</div>

					<div class="space-y-2">
						<Label for="mensagem">
							Mensagem
						</Label>

						<Textarea
							id="mensagem"
							rows={5}
							placeholder="Descreva sua necessidade..."
						/>
					</div>

					<Button
						class="w-full"
						size="lg"
					>
						Enviar Mensagem
					</Button>

					<p
						class="text-center text-xs text-muted-foreground"
					>
						Ao enviar este formulário você concorda
						com nossa Política de Privacidade.
					</p>
				</form>
			</div>
		</div>
	</div>
</section>