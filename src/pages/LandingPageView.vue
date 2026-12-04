<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from "vue";
import { useRoute, useRouter } from "vue-router";
import LandingBenefits from "../components/landing/LandingBenefits.vue";
import LandingCategories from "../components/landing/LandingCategories.vue";
import LandingFooterCta from "../components/landing/LandingFooterCta.vue";
import LandingGallery from "../components/landing/LandingGallery.vue";
import LandingHeader from "../components/landing/LandingHeader.vue";
import LandingHero from "../components/landing/LandingHero.vue";
import LandingOffer from "../components/landing/LandingOffer.vue";
import LandingReviews from "../components/landing/LandingReviews.vue";
import { getLandingPage } from "../data/landingPages";
import "../styles/landing.css";

const route = useRoute();
const router = useRouter();
const page = computed(() => getLandingPage(route.params.slug));
const activeShotId = ref("");

const musicalNotes = [
	{ symbol: "\u266A", x: "6%", y: "7%", size: "2.8rem", delay: "0s", duration: "11s", drift: "-18px", rotate: "-12deg", opacity: "0.16" },
	{ symbol: "\u266B", x: "89%", y: "14%", size: "2rem", delay: "1.8s", duration: "13s", drift: "18px", rotate: "10deg", opacity: "0.1" },
	{ symbol: "\u2669", x: "18%", y: "24%", size: "1.65rem", delay: "3s", duration: "10s", drift: "14px", rotate: "-8deg", opacity: "0.09" },
	{ symbol: "\u266C", x: "78%", y: "31%", size: "2.55rem", delay: "0.7s", duration: "14s", drift: "-20px", rotate: "15deg", opacity: "0.13" },
	{ symbol: "\u266A", x: "94%", y: "42%", size: "1.8rem", delay: "4s", duration: "12s", drift: "-12px", rotate: "-18deg", opacity: "0.08" },
	{ symbol: "\u266B", x: "7%", y: "50%", size: "2.2rem", delay: "2.4s", duration: "15s", drift: "21px", rotate: "8deg", opacity: "0.12" },
	{ symbol: "\u2669", x: "82%", y: "58%", size: "1.55rem", delay: "5s", duration: "11s", drift: "-16px", rotate: "-10deg", opacity: "0.09" },
	{ symbol: "\u266C", x: "23%", y: "65%", size: "2.6rem", delay: "1.2s", duration: "16s", drift: "18px", rotate: "12deg", opacity: "0.1" },
	{ symbol: "\u266A", x: "95%", y: "73%", size: "2.35rem", delay: "3.5s", duration: "13s", drift: "-19px", rotate: "-7deg", opacity: "0.14" },
	{ symbol: "\u266B", x: "9%", y: "82%", size: "1.9rem", delay: "6s", duration: "14s", drift: "16px", rotate: "10deg", opacity: "0.08" },
	{ symbol: "\u2669", x: "72%", y: "91%", size: "2.1rem", delay: "2s", duration: "12s", drift: "-15px", rotate: "-14deg", opacity: "0.11" },
	{ symbol: "\u266A", x: "3%", y: "18%", size: "1.7rem", delay: "1.1s", duration: "12s", drift: "16px", rotate: "-16deg", opacity: "0.12" },
	{ symbol: "\u266C", x: "96%", y: "23%", size: "2.1rem", delay: "4.5s", duration: "15s", drift: "-18px", rotate: "14deg", opacity: "0.1" },
	{ symbol: "\u266B", x: "12%", y: "34%", size: "1.5rem", delay: "2.7s", duration: "11s", drift: "12px", rotate: "-8deg", opacity: "0.09" },
	{ symbol: "\u266A", x: "87%", y: "38%", size: "2.6rem", delay: "0.4s", duration: "16s", drift: "-22px", rotate: "18deg", opacity: "0.13" },
	{ symbol: "\u2669", x: "2%", y: "47%", size: "2.15rem", delay: "5.2s", duration: "13s", drift: "18px", rotate: "-11deg", opacity: "0.1" },
	{ symbol: "\u266B", x: "97%", y: "54%", size: "1.65rem", delay: "1.9s", duration: "10s", drift: "-14px", rotate: "9deg", opacity: "0.12" },
	{ symbol: "\u266C", x: "14%", y: "61%", size: "2.35rem", delay: "3.8s", duration: "14s", drift: "15px", rotate: "-15deg", opacity: "0.1" },
	{ symbol: "\u266A", x: "91%", y: "67%", size: "1.8rem", delay: "6.2s", duration: "12s", drift: "-17px", rotate: "12deg", opacity: "0.09" },
	{ symbol: "\u266B", x: "4%", y: "75%", size: "2.45rem", delay: "2.1s", duration: "15s", drift: "20px", rotate: "-12deg", opacity: "0.13" },
	{ symbol: "\u2669", x: "86%", y: "80%", size: "1.55rem", delay: "4.8s", duration: "11s", drift: "-13px", rotate: "17deg", opacity: "0.1" },
	{ symbol: "\u266C", x: "18%", y: "89%", size: "2rem", delay: "0.9s", duration: "13s", drift: "14px", rotate: "-7deg", opacity: "0.09" },
	{ symbol: "\u266A", x: "94%", y: "95%", size: "2.3rem", delay: "3.2s", duration: "16s", drift: "-19px", rotate: "11deg", opacity: "0.12" },
	{ symbol: "\u266A", x: "28%", y: "10%", size: "1.45rem", delay: "2.6s", duration: "12s", drift: "15px", rotate: "-9deg", opacity: "0.08" },
	{ symbol: "\u266B", x: "68%", y: "19%", size: "1.8rem", delay: "5.4s", duration: "14s", drift: "-14px", rotate: "13deg", opacity: "0.1", tone: "gold" },
	{ symbol: "\u2669", x: "31%", y: "29%", size: "1.65rem", delay: "1.5s", duration: "11s", drift: "18px", rotate: "-15deg", opacity: "0.09" },
	{ symbol: "\u266C", x: "70%", y: "36%", size: "2.15rem", delay: "3.7s", duration: "15s", drift: "-16px", rotate: "8deg", opacity: "0.11" },
	{ symbol: "\u266A", x: "27%", y: "43%", size: "1.9rem", delay: "0.6s", duration: "13s", drift: "13px", rotate: "12deg", opacity: "0.1", tone: "gold" },
	{ symbol: "\u266B", x: "73%", y: "49%", size: "1.5rem", delay: "4.3s", duration: "10s", drift: "-12px", rotate: "-10deg", opacity: "0.08" },
	{ symbol: "\u2669", x: "30%", y: "56%", size: "2.25rem", delay: "2.8s", duration: "16s", drift: "17px", rotate: "-6deg", opacity: "0.1" },
	{ symbol: "\u266C", x: "69%", y: "63%", size: "1.7rem", delay: "5.8s", duration: "12s", drift: "-18px", rotate: "16deg", opacity: "0.1", tone: "gold" },
	{ symbol: "\u266A", x: "29%", y: "71%", size: "1.55rem", delay: "1.7s", duration: "14s", drift: "14px", rotate: "-13deg", opacity: "0.09" },
	{ symbol: "\u266B", x: "71%", y: "77%", size: "2.4rem", delay: "3.9s", duration: "15s", drift: "-16px", rotate: "9deg", opacity: "0.12" },
	{ symbol: "\u2669", x: "28%", y: "84%", size: "1.8rem", delay: "6.4s", duration: "11s", drift: "16px", rotate: "-8deg", opacity: "0.08", tone: "gold" },
	{ symbol: "\u266C", x: "68%", y: "92%", size: "2rem", delay: "2.3s", duration: "13s", drift: "-15px", rotate: "14deg", opacity: "0.1" },
];

const noteStyle = (note) => ({
	"--note-x": note.x,
	"--note-y": note.y,
	"--note-size": note.size,
	"--note-delay": note.delay,
	"--note-duration": note.duration,
	"--note-drift": note.drift,
	"--note-rotate": note.rotate,
	"--note-opacity": note.opacity,
});

let scrollObserver;

const setupScrollEffects = () => {
		scrollObserver?.disconnect();

		const elements = document.querySelectorAll(".landing-page .landing-reveal, .landing-page .landing-note");
		if (!("IntersectionObserver" in window)) {
			elements.forEach((element) => element.classList.add("is-visible"));
			return;
		}

		scrollObserver = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						entry.target.classList.add("is-visible");
						scrollObserver.unobserve(entry.target);
					}
				});
			},
			{ threshold: 0.12, rootMargin: "0px 0px -8%" },
		);

		elements.forEach((element) => scrollObserver.observe(element));
};

onMounted(() => nextTick(setupScrollEffects));
onBeforeUnmount(() => scrollObserver?.disconnect());

const activeImage = computed(() => {
	if (!page.value) return "";
	const activeShot = page.value.gallery.find((shot) => shot.id === activeShotId.value);
	return activeShot?.image || page.value.hero.image;
});

const activeImageAlt = computed(() => {
	if (!page.value) return "Produto em destaque";
	const activeShot = page.value.gallery.find((shot) => shot.id === activeShotId.value);
	return activeShot?.alt || page.value.hero.imageAlt;
});

const activeImageMode = computed(() => {
	if (!page.value) return "photo";
	const activeShot = page.value.gallery.find((shot) => shot.id === activeShotId.value);
	return activeShot?.transparent || page.value.hero.imageMode === "transparent" ? "transparent" : "photo";
});

const activeGalleryId = computed(() => {
	if (!page.value) return "";
	return activeShotId.value || page.value.gallery.find((shot) => shot.image === page.value.hero.image)?.id || page.value.gallery[0]?.id || "";
});

const themeStyles = computed(() => {
	if (!page.value) return {};
	return Object.fromEntries(
		Object.entries(page.value.theme).map(([key, value]) => [`--landing-${key.replace(/[A-Z]/g, (letter) => `-${letter.toLowerCase()}`)}`, value]),
	);
});

const scrollTo = (target) => {
	if (target.startsWith("/")) {
		router.push(target);
		return;
	}

	const section = document.getElementById(target);
	if (section) section.scrollIntoView({ behavior: "smooth", block: "start" });
};

const selectShot = (shotId) => {
	activeShotId.value = shotId;
};
</script>

<template>
	<div v-if="page" :class="['landing-page', `landing-page--${page.slug}`]" :style="themeStyles">
		<div class="landing-atmosphere" aria-hidden="true">
			<span
				v-for="(note, index) in musicalNotes"
				:key="index"
				:class="['landing-note', { 'landing-note--gold': note.tone === 'gold' }]"
				:style="noteStyle(note)"
			>{{ note.symbol }}</span>
		</div>

		<div
			v-if="page.announcement?.enabled === true"
			class="landing-announcement"
			:style="{ '--announcement-duration': page.announcement?.duration || '24s' }"
			aria-label="Informacao da pagina"
		>
			<div class="landing-announcement__track">
				<div v-for="copy in 2" :key="copy" class="landing-announcement__group" aria-hidden="true">
					<span v-for="item in 6" :key="item" class="landing-announcement__item">
						{{ page.announcement?.text }} <b>•</b>
					</span>
				</div>
			</div>
		</div>

		<div class="landing-site-navbar z-50">
			<LandingHeader :brand="page.brand" :navigation="page.navigation" :cart-link="page.cartLink" @navigate="scrollTo" />
		</div>

		<main class="landing-content">
			<LandingHero
				class="landing-reveal landing-reveal--hero"
				id="hero"
				:hero="page.hero"
				:image="activeImage"
				:image-mode="activeImageMode"
				@primary="scrollTo('offer')"
				@secondary="scrollTo('products')"
			/>
			<LandingGallery class="landing-reveal" id="products" :items="page.gallery" :active-id="activeGalleryId" @select="selectShot" />
			<LandingReviews class="landing-reveal" :section="page.reviews" />
			<LandingOffer class="landing-reveal" id="offer" :offer="page.offer" @action="scrollTo('contact')" />
			<LandingBenefits class="landing-reveal" :section="page.benefits" />
			<LandingCategories class="landing-reveal" id="categories" :section="page.categories" @navigate="scrollTo" />
			<LandingFooterCta
				class="landing-reveal"
				:brand="page.brand"
				:product-image="activeImage"
				:product-image-alt="activeImageAlt"
				:section="page.finalCta"
				:footer="page.footer"
				@action="scrollTo('offer')"
			/>
		</main>

	</div>

	<div v-else class="landing-not-found">
		<h1>Landing page não encontrada</h1>
		<router-link to="/">Voltar para o início</router-link>
	</div>
</template>
