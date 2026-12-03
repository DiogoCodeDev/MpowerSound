<script setup>
import { nextTick, onBeforeUnmount, ref, watch } from "vue";
import LandingIcon from "./LandingIcon.vue";

const props = defineProps({
	hero: { type: Object, required: true },
	image: { type: String, required: true },
	imageMode: { type: String, default: "photo" },
});

defineEmits(["primary", "secondary"]);

const isImageChanging = ref(false);
let jumpTimer;

watch(
	() => props.image,
	() => {
		isImageChanging.value = false;
		clearTimeout(jumpTimer);

		nextTick(() => {
			isImageChanging.value = true;
			jumpTimer = setTimeout(() => {
				isImageChanging.value = false;
			}, 650);
		});
	},
);

onBeforeUnmount(() => clearTimeout(jumpTimer));
</script>

<template>
	<section class="landing-hero landing-container" aria-labelledby="landing-hero-title">
		<div class="landing-hero__copy">
			<div class="landing-kicker">
				<span class="landing-kicker__line"></span>
				<span>{{ hero.eyebrow }}</span>
			</div>
			<h1 id="landing-hero-title">
				<span
					v-for="(line, index) in hero.titleLines"
					:key="line"
					:class="{ 'landing-hero__title-line--muted': hero.titleLastLineMuted && index === hero.titleLines.length - 1 }"
				>
					{{ line }}
					<span v-if="hero.titleAccent && index === hero.titleLines.length - 1" class="landing-hero__title-accent">
						{{ hero.titleAccent }}
					</span>
				</span>
			</h1>
			<p>{{ hero.description }}</p>
			<div class="landing-hero__actions">
				<a
					v-if="hero.primaryLink"
					class="landing-button landing-button--light"
					:href="hero.primaryLink"
					target="_blank"
					rel="noopener noreferrer"
				>
					<LandingIcon name="cart" :size="22" />
					{{ hero.primaryAction }}
				</a>
				<button v-else class="landing-button landing-button--light" type="button" @click="$emit('primary')">
					<LandingIcon name="cart" :size="22" />
					{{ hero.primaryAction }}
				</button>
				<a
					v-if="hero.secondaryLink"
					class="landing-button landing-button--ghost"
					:href="hero.secondaryLink"
					:download="hero.secondaryDownload || undefined"
				>
					<LandingIcon name="play" :size="34" />
					{{ hero.secondaryAction }}
				</a>
				<button v-else class="landing-button landing-button--ghost" type="button" @click="$emit('secondary')">
					<LandingIcon name="play" :size="34" />
					{{ hero.secondaryAction }}
				</button>
			</div>
		</div>

		<div class="landing-hero__visual" aria-label="Imagem do produto em destaque">
			<div class="landing-hero__glow"></div>
			<div class="landing-hero__image-stage" :class="{ 'is-transparent-image': imageMode === 'transparent' }">
				<img :class="{ 'is-switching': isImageChanging }" :src="image" :alt="hero.imageAlt" />
			</div>
		</div>
	</section>
</template>
