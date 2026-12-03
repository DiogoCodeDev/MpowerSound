<script setup>
import LandingIcon from "./LandingIcon.vue";

defineProps({ offer: { type: Object, required: true } });
defineEmits(["action"]);
</script>

<template>
	<section class="landing-offer landing-container" aria-labelledby="offer-title">
		<div class="landing-offer__copy">
			<div class="landing-kicker landing-kicker--dark">
				<span class="landing-kicker__line"></span>
				<span>{{ offer.eyebrow }}</span>
			</div>
			<h2 id="offer-title">
				<span v-for="line in offer.titleLines" :key="line">{{ line }}</span>
			</h2>
			<p>{{ offer.description }}</p>
		</div>

		<div class="landing-offer__price">
			<div class="landing-offer__price-top">
				<span class="landing-offer__old-price">{{ offer.oldPrice }}</span>
			<span class="landing-discount">{{ offer.discount }}</span>
			</div>
			<strong>{{ offer.price }}</strong>
			<span class="landing-offer__installments">{{ offer.installments }}</span>
			<a
				v-if="offer.link"
				class="landing-button landing-button--dark"
				:href="offer.link"
				target="_blank"
				rel="noopener noreferrer"
			>
				<LandingIcon name="cart" :size="22" />
				{{ offer.action }}
			</a>
			<button v-else class="landing-button landing-button--dark" type="button" @click="$emit('action')">
				<LandingIcon name="cart" :size="22" />
				{{ offer.action }}
			</button>
		</div>
	</section>
</template>
