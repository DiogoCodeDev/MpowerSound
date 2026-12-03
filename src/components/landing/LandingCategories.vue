<script setup>
import LandingIcon from "./LandingIcon.vue";

defineProps({ section: { type: Object, required: true } });
defineEmits(["navigate"]);
</script>

<template>
	<section class="landing-section landing-categories landing-container" aria-labelledby="categories-title">
		<div class="landing-section__heading">
			<div class="landing-section__heading-copy">
				<div class="landing-kicker">
					<span class="landing-kicker__line"></span>
					<span>{{ section.eyebrow }}</span>
				</div>
				<h2 id="categories-title">
					<span v-for="line in section.titleLines" :key="line">{{ line }}</span>
				</h2>
			</div>
		</div>

		<div class="landing-category-grid">
			<button
				v-for="item in section.items"
				:key="item.label"
				class="landing-category-card"
				type="button"
				@click="$emit('navigate', item.target)"
			>
				<LandingIcon :name="item.icon" :size="34" />
				<strong>{{ item.label }}</strong>
				<span class="landing-category-card__link">Explorar <LandingIcon name="arrow-right" :size="17" /></span>
			</button>
		</div>
	</section>
</template>
