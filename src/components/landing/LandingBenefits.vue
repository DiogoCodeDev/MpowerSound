<script setup>
import LandingIcon from "./LandingIcon.vue";

defineProps({ section: { type: Object, required: true } });
</script>

<template>
	<section class="landing-benefits landing-container" aria-labelledby="benefits-title">
		<div class="landing-benefits__heading">
			<div class="landing-kicker">
				<span class="landing-kicker__line"></span>
				<span>{{ section.eyebrow }}</span>
			</div>
			<h2 id="benefits-title">
				<span v-for="line in section.titleLines" :key="line">{{ line }}</span>
			</h2>
		</div>

		<div class="landing-benefits__grid">
			<article v-for="item in section.items" :key="item.title" class="landing-benefit">
				<div class="landing-benefit__icon"><LandingIcon :name="item.icon" :size="31" /></div>
				<div>
					<h3>{{ item.title }}</h3>
					<p>{{ item.description }}</p>
				</div>
			</article>
		</div>
	</section>
</template>
