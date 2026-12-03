<script setup>
import { ref } from "vue";
import LandingIcon from "./LandingIcon.vue";

defineProps({
	brand: { type: Object, required: true },
	navigation: { type: Array, default: () => [] },
	cartLink: { type: String, default: "" },
});

const emit = defineEmits(["navigate"]);
const isMenuOpen = ref(false);

const handleNavigate = (target) => {
	isMenuOpen.value = false;
	emit("navigate", target);
};
</script>

<template>
	<header class="landing-header">
		<div class="landing-container landing-header__inner">
			<a class="landing-brand" href="#hero" @click.prevent="handleNavigate('hero')">
				<img v-if="brand.logo" :src="brand.logo" :alt="brand.name" />
				<span v-else>{{ brand.name }}</span>
			</a>

			<nav class="landing-nav" aria-label="Navegação principal">
				<a
					v-for="item in navigation"
					:key="item.target"
					href="#"
					@click.prevent="handleNavigate(item.target)"
				>
					{{ item.label }}
				</a>
			</nav>

			<a
				v-if="cartLink"
				class="landing-cart-button"
				:href="cartLink"
				target="_blank"
				rel="noopener noreferrer"
				aria-label="Comprar no Mercado Livre"
			>
				<LandingIcon name="cart" :size="22" />
			</a>
			<button v-else class="landing-cart-button" type="button" aria-label="Ir para a oferta" @click="handleNavigate('offer')">
				<LandingIcon name="cart" :size="22" />
			</button>

			<button
				class="landing-menu-toggle"
				type="button"
				:aria-expanded="isMenuOpen"
				aria-label="Abrir menu"
				@click="isMenuOpen = !isMenuOpen"
			>
				<span></span><span></span><span></span>
			</button>
		</div>

		<div v-if="isMenuOpen" class="landing-mobile-nav landing-container">
			<a
				v-for="item in navigation"
				:key="`mobile-${item.target}`"
				href="#"
				@click.prevent="handleNavigate(item.target)"
			>
				{{ item.label }}
			</a>
		</div>
	</header>
</template>
