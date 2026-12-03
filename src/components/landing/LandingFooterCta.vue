<script setup>
import LandingIcon from "./LandingIcon.vue";
import dcodevLogo from "../../assets/img/icons/dcodev-white_1.webp";

defineProps({
	section: { type: Object, required: true },
	brand: { type: Object, required: true },
	footer: { type: Object, required: true },
	productImage: { type: String, default: "" },
	productImageAlt: { type: String, default: "Produto em destaque" },
});

defineEmits(["action"]);
</script>

<template>
	<section id="contact" class="landing-footer landing-container" aria-label="Chamada final">
		<div class="landing-footer__cta">
			<div class="landing-footer__brand">
				<img v-if="productImage" class="landing-footer__product-image" :src="productImage" :alt="productImageAlt" />
				<img v-else-if="brand.logo" class="landing-footer__brand-logo" :src="brand.logo" :alt="brand.name" />
				<span v-else>{{ brand.name }}</span>
			</div>
			<div class="landing-footer__copy">
				<h2>{{ section.title }}</h2>
				<p>{{ section.description }}</p>
			</div>
			<a
				v-if="section.link"
				class="landing-button landing-button--dark"
				:href="section.link"
				target="_blank"
				rel="noopener noreferrer"
			>
				<LandingIcon name="cart" :size="22" />
				{{ section.action }}
			</a>
			<button v-else class="landing-button landing-button--dark" type="button" @click="$emit('action')">
				<LandingIcon name="cart" :size="22" />
				{{ section.action }}
			</button>
		</div>
		<div class="landing-footer__bottom">
			<div class="landing-footer__legal" :class="{ 'landing-footer__legal--stacked': footer.poweredBelowCopyright }">
				<span>{{ footer.copyright }}</span>
				<span class="landing-footer__powered">
					<span>Powered by</span>
					<a href="https://wa.me/5519983904078" target="_blank" rel="noopener noreferrer" aria-label="Falar com a DCODEV pelo WhatsApp">
						<img :src="dcodevLogo" alt="DCODEV" />
					</a>
				</span>
			</div>
			<a
				v-if="footer.contactLink"
				class="landing-footer__contact"
				:href="footer.contactLink"
				target="_blank"
				rel="noopener noreferrer"
			>
				<LandingIcon name="whatsapp" :size="18" />
				{{ footer.contactLabel }}
			</a>
			<span v-else class="landing-footer__contact">
				<LandingIcon name="whatsapp" :size="18" />
				{{ footer.contactLabel }}
			</span>
		</div>
	</section>
</template>
