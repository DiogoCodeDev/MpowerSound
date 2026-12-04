<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue";
import { RouterLink } from "vue-router";

const sectionRef = ref(null);
const isVisible = ref(false);
let visibilityObserver;

const products = [
	{
		slug: "invisi-ih02",
		name: "INVISI IH-02",
		category: "Amplificador Bluetooth",
		power: "30W RMS x2",
		description: "Som ambiente compacto, com Bluetooth e duas saídas para alto-falantes.",
		image: "/products/invisi1.png",
		accent: "#409845",
		accentRgb: "64, 152, 69",
		link: "/invisi-ih02",
		cta: "Conhecer produto",
	},
	{
		slug: "invisi-ih04",
		name: "INVISI IH-04",
		category: "Amplificador Bluetooth",
		power: "30W RMS x4",
		description: "Mais canais para distribuir seu som com praticidade em diferentes ambientes.",
		image: "/products/invisi5.png",
		accent: "#834ab5",
		accentRgb: "131, 74, 181",
		link: "/invisi-ih04",
		cta: "Conhecer produto",
	},
	{
		slug: "mp20",
		name: "MUTANT MP 20",
		category: "Amplificador para guitarra",
		power: "20W RMS",
		description: "Clean, Drive e controle de timbre para você encontrar sua identidade sonora.",
		image: "/products/mp20.png",
		accent: "#d7b15b",
		accentRgb: "215, 177, 91",
		link: "/mp20",
		comingSoon: true,
 	},
];

onMounted(() => {
	if (!sectionRef.value || !("IntersectionObserver" in window)) {
		isVisible.value = true;
		return;
	}

	visibilityObserver = new IntersectionObserver(
		(entries) => {
			if (entries[0]?.isIntersecting) {
				isVisible.value = true;
				visibilityObserver.disconnect();
			}
		},
		{ threshold: 0.14, rootMargin: "0px 0px -8%" },
	);

	visibilityObserver.observe(sectionRef.value);
});

onBeforeUnmount(() => visibilityObserver?.disconnect());
</script>

<template>
	<section ref="sectionRef" class="featured-products" :class="{ 'is-visible': isVisible }" aria-labelledby="featured-products-title">
		<div class="featured-products__container">
			<div class="featured-products__heading">
				<div class="featured-products__copy">
					<h2 id="featured-products-title">Conheça nossos <span>destaques.</span></h2>
					<p>Soluções Mpower para diferentes ambientes e estilos.</p>
				</div>
				<div class="featured-products__kicker">
					<span class="featured-products__kicker-line"></span>
					<span>Em destaque</span>
				</div>
			</div>

			<div class="featured-products__grid">
				<component
					:is="product.comingSoon ? 'div' : RouterLink"
					v-for="product in products"
					:key="product.slug"
					:to="product.comingSoon ? undefined : product.link"
					:class="[
						'featured-product-card',
						{ 'featured-product-card--coming-soon': product.comingSoon },
						`featured-product-card--${product.slug}`,
					]"
					:style="{ '--product-accent': product.accent, '--product-accent-rgb': product.accentRgb }"
					:aria-label="product.comingSoon ? `${product.name}, em breve` : `Conheça ${product.name}`"
				>
					<div class="featured-product-card__topline">
						<span>{{ product.category }}</span>
						<span v-if="product.comingSoon" class="featured-product-card__status">Em breve</span>
					</div>

					<div class="featured-product-card__visual">
						<div class="featured-product-card__glow"></div>
						<img :src="product.image" :alt="product.name" loading="lazy" />
					</div>

					<div class="featured-product-card__content">
						<div>
							<h3>{{ product.name }}</h3>
							<strong>{{ product.power }}</strong>
							<p>{{ product.description }}</p>
						</div>
						<span class="featured-product-card__action">
							{{ product.comingSoon ? "Disponível em breve" : product.cta }}
							<span aria-hidden="true">+</span>
						</span>
					</div>
				</component>
			</div>
		</div>
	</section>
</template>

<style scoped>
.featured-products {
	position: relative;
	overflow: hidden;
	padding: clamp(3.5rem, 6vw, 5.5rem) 0 clamp(4rem, 7vw, 6rem);
	background:
		radial-gradient(circle at 14% 18%, rgba(255, 255, 255, 0.08), transparent 24rem),
		linear-gradient(180deg, #070707 0%, #0d0d0d 100%);
	color: #f7f7f7;
}

.featured-products::after {
	position: absolute;
	inset: auto -10rem -18rem auto;
	width: 32rem;
	height: 32rem;
	border: 1px solid rgba(255, 255, 255, 0.06);
	border-radius: 50%;
	content: "";
	pointer-events: none;
}

.featured-products__container {
	position: relative;
	z-index: 1;
	width: 100%;
	margin: 0;
	padding-inline: 1.75rem;
}

.featured-products__heading {
	display: grid;
	grid-template-columns: minmax(0, 1.45fr) minmax(180px, 0.55fr);
	gap: clamp(2rem, 7vw, 7rem);
	align-items: start;
	margin-bottom: clamp(2rem, 4vw, 3rem);
}

.featured-products__copy,
.featured-products__kicker,
.featured-product-card {
	opacity: 0;
	transform: translate3d(0, 28px, 0);
	transition: opacity 700ms ease, transform 750ms cubic-bezier(0.2, 0.75, 0.25, 1);
}

.featured-products__copy {
	transition-delay: 80ms;
}

.featured-products__kicker {
	transition-delay: 180ms;
}

.featured-product-card:nth-child(1) {
	transition-delay: 260ms;
}

.featured-product-card:nth-child(2) {
	transition-delay: 370ms;
}

.featured-product-card:nth-child(3) {
	transition-delay: 480ms;
}

.featured-products.is-visible .featured-products__copy,
.featured-products.is-visible .featured-products__kicker,
.featured-products.is-visible .featured-product-card {
	opacity: 1;
	transform: translate3d(0, 0, 0);
}

.featured-products__kicker {
	justify-self: end;
	margin-top: 0.25rem;
}

.featured-products__kicker {
	display: inline-flex;
	align-items: center;
	gap: 1rem;
	color: #d7b15b;
	font-size: 0.66rem;
	font-weight: 700;
	letter-spacing: 0.18em;
	line-height: 1.2;
	text-transform: uppercase;
}

.featured-products__kicker-line {
	display: block;
	width: 2.4rem;
	height: 2px;
	background: currentColor;
}

.featured-products h2 {
	max-width: 700px;
	margin: 0;
	font-size: clamp(1.9rem, 3.4vw, 3.6rem);
	font-style: italic;
	font-weight: 900;
	letter-spacing: -0.06em;
	line-height: 0.98;
	text-transform: uppercase;
}

.featured-products h2 span {
	display: block;
	color: #9d9d9d;
}

.featured-products__heading p {
	max-width: 530px;
	margin: 0.9rem 0 0;
	color: #b9b9b9;
	font-size: 0.9rem;
	line-height: 1.55;
}

.featured-products__grid {
	display: grid;
	grid-template-columns: repeat(3, minmax(0, 1fr));
	gap: 1rem;
}

.featured-product-card {
	position: relative;
	display: flex;
	min-width: 0;
	min-height: 510px;
	flex-direction: column;
	justify-content: space-between;
	overflow: hidden;
	padding: 1.25rem 1.25rem 1.35rem;
	border: 1px solid rgba(255, 255, 255, 0.14);
	border-radius: 16px;
	background: linear-gradient(160deg, rgba(var(--product-accent-rgb), 0.13), #111 44%, #0b0b0b 100%);
	color: inherit;
	text-decoration: none;
	transition: transform 220ms ease, border-color 220ms ease, box-shadow 220ms ease;
}

.featured-product-card::before {
	position: absolute;
	inset: 0 auto 0 0;
	width: 4px;
	background: var(--product-accent);
	content: "";
}

.featured-product-card:hover {
	border-color: var(--product-accent);
	box-shadow: 0 20px 50px rgba(var(--product-accent-rgb), 0.16);
	transform: translateY(-5px);
}

.featured-product-card--coming-soon {
	cursor: default;
	opacity: 0.84;
}

.featured-product-card--coming-soon:hover {
	border-color: rgba(255, 255, 255, 0.2);
	box-shadow: none;
	transform: none;
}

.featured-product-card__topline {
	display: flex;
	align-items: center;
	justify-content: space-between;
	gap: 1rem;
	color: #b9b9b9;
	font-size: 0.68rem;
	font-weight: 700;
	letter-spacing: 0.12em;
	text-transform: uppercase;
}

.featured-product-card__status {
	padding: 0.35rem 0.55rem;
	border: 1px solid rgba(var(--product-accent-rgb), 0.65);
	border-radius: 999px;
	color: var(--product-accent);
	font-size: 0.6rem;
	letter-spacing: 0.08em;
	white-space: nowrap;
}

.featured-product-card__visual {
	position: relative;
	display: grid;
	place-items: center;
	height: 245px;
	margin: 1rem -0.25rem 0;
}

.featured-product-card__visual::before {
	position: absolute;
	width: 72%;
	height: 48%;
	border-radius: 50%;
	background: var(--product-accent);
	content: "";
	filter: blur(30px);
	opacity: 0.2;
	transform: translateY(0.75rem);
}

.featured-product-card__glow {
	position: absolute;
	width: 80%;
	aspect-ratio: 1;
	border-radius: 50%;
	background: radial-gradient(circle, rgba(var(--product-accent-rgb), 0.34), transparent 68%);
	filter: blur(18px);
	opacity: 0.85;
}

.featured-product-card__visual img {
	position: relative;
	display: block;
	width: 100%;
	height: 100%;
	margin: auto;
	object-fit: contain;
	object-position: center;
	filter: drop-shadow(0 24px 24px rgba(0, 0, 0, 0.45));
	transition: transform 260ms ease;
}

.featured-product-card--mp20 .featured-product-card__visual img {
	width: 70%;
	height: 70%;
}

.featured-product-card--invisi-ih02 .featured-product-card__visual img {
	width: 80%;
	height: 80%;
}

.featured-product-card--invisi-ih04 .featured-product-card__visual img {
	width: 83%;
	height: 83%;
}

.featured-product-card:hover .featured-product-card__visual img {
	transform: scale(1.05);
}

.featured-product-card--coming-soon:hover .featured-product-card__visual img {
	transform: none;
}

.featured-product-card__content {
	display: flex;
	min-height: 160px;
	flex-direction: column;
	justify-content: space-between;
	padding-top: 1rem;
	border-top: 1px solid rgba(255, 255, 255, 0.12);
}

.featured-product-card h3 {
	margin: 0;
	font-size: clamp(1.4rem, 2.2vw, 2rem);
	font-style: italic;
	font-weight: 900;
	letter-spacing: -0.05em;
	line-height: 1;
	text-transform: uppercase;
}

.featured-product-card strong {
	display: inline-block;
	margin-top: 0.6rem;
	color: var(--product-accent);
	font-size: 0.78rem;
	font-weight: 800;
	letter-spacing: 0.12em;
	text-transform: uppercase;
}

.featured-product-card p {
	max-width: 300px;
	margin: 0.7rem 0 0;
	color: #b9b9b9;
	font-size: 0.84rem;
	line-height: 1.45;
}

.featured-product-card__action {
	display: inline-flex;
	align-items: center;
	justify-content: space-between;
	gap: 1rem;
	margin-top: 1.3rem;
	color: #f7f7f7;
	font-size: 0.78rem;
	font-weight: 700;
	letter-spacing: 0.02em;
}

.featured-product-card__action span {
	display: grid;
	place-items: center;
	width: 2rem;
	height: 2rem;
	border: 1px solid var(--product-accent);
	border-radius: 50%;
	color: var(--product-accent);
	font-size: 1.05rem;
	line-height: 1;
	transition: background-color 220ms ease, color 220ms ease;
}

.featured-product-card:hover .featured-product-card__action span {
	background: var(--product-accent);
	color: #090909;
}

.featured-product-card--coming-soon:hover .featured-product-card__action span {
	background: transparent;
	color: var(--product-accent);
}

@media (min-width: 768px) {
	.featured-products__container {
		padding-inline: 5rem;
	}
}

@media (min-width: 1024px) {
	.featured-products__container {
		padding-inline: 8rem;
	}

	.featured-product-card--invisi-ih02 .featured-product-card__visual img {
		top: -10px;
	}

	.featured-product-card--mp20 .featured-product-card__visual img {
		top: -14px;
	}
}

@media (max-width: 900px) {
	.featured-products__heading {
		grid-template-columns: 1fr;
		gap: 1.5rem;
	}

	.featured-products__kicker {
		justify-self: start;
		margin-top: 0;
	}

	.featured-products__grid {
		grid-template-columns: repeat(2, minmax(0, 1fr));
	}

	.featured-product-card:last-child {
		grid-column: 1 / -1;
		min-height: 390px;
	}

	.featured-product-card:last-child .featured-product-card__visual {
		height: 200px;
	}
}

@media (max-width: 600px) {
	.featured-products {
		padding-inline: 0;
	}

	.featured-products__grid {
		grid-template-columns: 1fr;
	}

	.featured-product-card,
	.featured-product-card:last-child {
		grid-column: auto;
		min-height: 455px;
	}

	.featured-product-card:last-child .featured-product-card__visual,
	.featured-product-card__visual {
		height: 225px;
	}
}

@media (prefers-reduced-motion: reduce) {
	.featured-products__copy,
	.featured-products__kicker,
	.featured-product-card,
	.featured-product-card__visual img,
	.featured-product-card__action span {
		opacity: 1;
		transform: none;
		transition-duration: 0.01ms;
	}
}
</style>
