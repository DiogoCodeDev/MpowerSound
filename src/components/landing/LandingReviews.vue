<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps({
	section: { type: Object, required: true },
});

const activeReview = ref(0);
const visibleReviewCount = ref(1);
const reviewsViewport = ref(null);
let autoplayTimer;

const pageStarts = computed(() => {
	const count = props.section.items.length;
	const visibleCount = visibleReviewCount.value;
	const maxStart = Math.max(0, count - visibleCount);
	const starts = [];

	for (let index = 0; index < count; index += visibleCount) {
		const start = Math.min(index, maxStart);
		if (!starts.includes(start)) starts.push(start);
	}

	return starts.length ? starts : [0];
});

const activePage = computed(() => {
	return pageStarts.value.reduce((closestIndex, start, index) => {
		const closestDistance = Math.abs(pageStarts.value[closestIndex] - activeReview.value);
		const distance = Math.abs(start - activeReview.value);
		return distance < closestDistance ? index : closestIndex;
	}, 0);
});

const reviewCards = () => [...(reviewsViewport.value?.querySelectorAll(".landing-review-card") || [])];

const goToReview = (index) => {
	const cards = reviewCards();
	if (!cards.length) return;

	const maxStart = Math.max(0, cards.length - visibleReviewCount.value);
	const nextIndex = Math.max(0, Math.min(index, maxStart));
	activeReview.value = nextIndex;
	reviewsViewport.value?.scrollTo({ left: cards[nextIndex].offsetLeft, behavior: "smooth" });
};

const previousReview = () => goToReview(pageStarts.value[Math.max(0, activePage.value - 1)]);
const nextReview = () => goToReview(pageStarts.value[Math.min(pageStarts.value.length - 1, activePage.value + 1)]);

const updateVisibleReviewCount = () => {
	const width = window.innerWidth;
	visibleReviewCount.value = width >= 1024 ? 3 : width >= 661 ? 2 : 1;
	activeReview.value = Math.min(activeReview.value, Math.max(0, props.section.items.length - visibleReviewCount.value));
};

const stopAutoplay = () => {
	if (autoplayTimer) {
		window.clearInterval(autoplayTimer);
		autoplayTimer = undefined;
	}
};

const startAutoplay = () => {
	stopAutoplay();

	const settings = props.section.carousel || {};
	const enabled = settings.enabled !== false && settings.autoplay !== false;
	const prefersReducedMotion = window.matchMedia?.("(prefers-reduced-motion: reduce)")?.matches;
	if (!enabled || prefersReducedMotion || props.section.items.length < 2) return;

	const interval = Math.max(Number(settings.interval) || 3000, 3000);
	autoplayTimer = window.setInterval(() => {
		const nextPage = activePage.value >= pageStarts.value.length - 1 ? 0 : activePage.value + 1;
		goToReview(pageStarts.value[nextPage]);
	}, interval);
};

const handleReviewScroll = () => {
	const cards = reviewCards();
	if (!cards.length || !reviewsViewport.value) return;

	const currentLeft = reviewsViewport.value.scrollLeft;
	activeReview.value = cards.reduce((closestIndex, card, index) => {
		const closestDistance = Math.abs(cards[closestIndex].offsetLeft - currentLeft);
		const distance = Math.abs(card.offsetLeft - currentLeft);
		return distance < closestDistance ? index : closestIndex;
	}, 0);
};

onMounted(() => {
	updateVisibleReviewCount();
	window.addEventListener("resize", updateVisibleReviewCount);
	startAutoplay();
});

onBeforeUnmount(() => {
	stopAutoplay();
	window.removeEventListener("resize", updateVisibleReviewCount);
});
</script>

<template>
	<section
		class="landing-reviews landing-container"
		aria-labelledby="reviews-title"
		@mouseenter="stopAutoplay"
		@mouseleave="startAutoplay"
		@focusin="stopAutoplay"
		@focusout="startAutoplay"
	>
		<div class="landing-reviews__heading">
			<div class="landing-kicker">
				<span class="landing-kicker__line"></span>
				<span>{{ props.section.eyebrow }}</span>
			</div>
			<h2 id="reviews-title">
				<span v-for="line in props.section.titleLines" :key="line">{{ line }}</span>
			</h2>
		</div>

		<div class="landing-reviews__viewport" ref="reviewsViewport" @scroll.passive="handleReviewScroll">
			<div class="landing-reviews__grid">
				<article v-for="review in props.section.items" :key="review.name" class="landing-review-card">
					<div class="landing-review-card__top">
						<div class="landing-review-card__photo-frame">
							<img :src="review.photo" :alt="`Foto de ${review.name}`" loading="lazy" />
						</div>
						<div class="landing-review-card__rating" :aria-label="`${review.rating} de 5 estrelas`">
							<span v-for="star in 5" :key="star" :class="{ 'is-muted': star > review.rating }">&#9733;</span>
						</div>
					</div>

					<blockquote>&ldquo;{{ review.quote }}&rdquo;</blockquote>

					<div class="landing-review-card__author">
						<strong>{{ review.name }}</strong>
						<span>{{ review.role }}</span>
					</div>
				</article>
			</div>
		</div>

		<div v-if="pageStarts.length > 1" class="landing-reviews__controls" aria-label="Navegacao das avaliacoes">
			<button type="button" class="landing-reviews__arrow" aria-label="Avaliacao anterior" :disabled="activePage === 0" @click="previousReview">&lsaquo;</button>
			<div class="landing-reviews__dots">
				<button
					v-for="(_, index) in pageStarts"
					:key="index"
					type="button"
					class="landing-reviews__dot"
					:class="{ 'is-active': activePage === index }"
					:aria-label="`Ir para grupo de avaliacoes ${index + 1}`"
					:aria-current="activePage === index ? 'true' : undefined"
					@click="goToReview(pageStarts[index])"
				></button>
			</div>
			<button type="button" class="landing-reviews__arrow" aria-label="Proxima avaliacao" :disabled="activePage === pageStarts.length - 1" @click="nextReview">&rsaquo;</button>
		</div>
	</section>
</template>
