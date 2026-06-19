<script lang="ts">
	import { resolve } from '$app/paths';
	import {
		Mail,
		MessageCircle,
		MapPin,
		// LinkedinIcon as LinkedIn,
		// GithubIcon,
		// InstagramIcon,
		// YoutubeIcon
	} from '@lucide/svelte';
</script>

<footer class="border-t bg-background">
	<div class="container mx-auto px-6 py-16">
		<div class="grid gap-12 md:grid-cols-2 lg:grid-cols-5">
			<!-- Marca -->
			<div class="lg:col-span-2">
				<div class="mb-4 flex items-center gap-3">
					
					<div style="background-color: white; border-radius: 12px; padding: 4px">
						<img
							src="/logo.svg"
							alt="StatCode"
							class="h-10 w-auto"
						/>
					</div>

					<h3 class="text-2xl font-bold text-secondary">
						Stat<span class="text-primary">Code</span>
					</h3>
				</div>

				<p class="max-w-sm text-muted-foreground">
					Transformando dados em conhecimento por meio de
					estatística, programação, ciência de dados e
					inteligência artificial.
				</p>

				<div class="mt-6 flex gap-4">
					<!-- TODO social media icons -->
					<!-- <a
						href="#"
						aria-label="YouTube"
						class="text-muted-foreground transition-colors hover:text-primary"
					>
						<Youtube size={20} />
					</a> -->
				</div>
			</div>

			<!-- Serviços -->
			<div>
				<h4 class="mb-4 font-semibold text-foreground">
					Serviços
				</h4>

				<ul class="space-y-3 text-sm">
					<li>
						<a
							href="#estatistica"
							class="text-muted-foreground hover:text-primary"
						>
							Estatística
						</a>
					</li>

					<li>
						<a
							href="#programacao"
							class="text-muted-foreground hover:text-primary"
						>
							Programação
						</a>
					</li>

					<li>
						<a
							href="#datascience"
							class="text-muted-foreground hover:text-primary"
						>
							Ciência de Dados
						</a>
					</li>

					<li>
						<a
							href="#ia"
							class="text-muted-foreground hover:text-primary"
						>
							Inteligência Artificial
						</a>
					</li>

					<li>
						<a
							href="#contato"
							class="text-muted-foreground hover:text-primary"
						>
							Consultoria
						</a>
					</li>
				</ul>
			</div>

			<!-- Empresa -->
			<div>
				<h4 class="mb-4 font-semibold text-foreground">
					Empresa
				</h4>

				<ul class="space-y-3 text-sm">
					<li>
						<a
							href="#sobre"
							class="text-muted-foreground hover:text-primary"
						>
							Sobre Nós
						</a>
					</li>

					<li>
						<a
							href="#audience"
							class="text-muted-foreground hover:text-primary"
						>
							Quem Atendemos
						</a>
					</li>

					<li>
						<a
							href="#testimonials"
							class="text-muted-foreground hover:text-primary"
						>
							Depoimentos
						</a>
					</li>

					<li>
						<a
							href="#faq"
							class="text-muted-foreground hover:text-primary"
						>
							FAQ
						</a>
					</li>

					<li>
						<a
							href="#contato"
							class="text-muted-foreground hover:text-primary"
						>
							Contato
						</a>
					</li>
				</ul>
			</div>

			<!-- Legal -->
			<div>
				<h4 class="mb-4 font-semibold text-foreground">
					Legal
				</h4>

				<ul class="space-y-3 text-sm">
					<li>
						<a
							href={resolve("/politica-de-privacidade")}
							class="text-muted-foreground hover:text-primary"
						>
							Política de Privacidade
						</a>
					</li>

					<li>
						<a
							href={resolve("/termos-de-uso")}
							class="text-muted-foreground hover:text-primary"
						>
							Termos de Uso
						</a>
					</li>

					<li>
						<a
							href={resolve("/cookies")}
							class="text-muted-foreground hover:text-primary"
						>
							Política de Cookies
						</a>
					</li>

					<li>
						<a
							href={resolve("/lgpd")}
							class="text-muted-foreground hover:text-primary"
						>
							LGPD
						</a>
					</li>
				</ul>
			</div>
		</div>

		<!-- Contato -->
		<div
			class="mt-12 grid gap-6 border-t pt-8 md:grid-cols-3"
		>
			<div class="flex items-center gap-3">
				<Mail
					size={18}
					class="text-primary"
				/>

				<span class="text-sm text-muted-foreground">
					contato@statcode.com.br
				</span>
			</div>

			<div class="flex items-center gap-3">
				<MessageCircle
					size={18}
					class="text-primary"
				/>

				<span class="text-sm text-muted-foreground">
					WhatsApp
				</span>
			</div>

			<div class="flex items-center gap-3">
				<MapPin
					size={18}
					class="text-primary"
				/>

				<span class="text-sm text-muted-foreground">
					Tietê - SP, Brasil
				</span>
			</div>
		</div>

		<!-- Copyright -->
		<div
			class="mt-8 flex flex-col items-center justify-between gap-4 border-t pt-6 text-sm text-muted-foreground md:flex-row"
		>
			<p>
				© {new Date().getFullYear()} StatCode.
				Todos os direitos reservados.
			</p>

			<p>
				Estatística • Programação • Ciência de Dados • IA
			</p>
		</div>
	</div>
</footer>