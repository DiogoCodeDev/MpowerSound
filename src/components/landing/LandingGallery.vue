<script setup>
defineProps({
	items: { type: Array, default: () => [] },
	activeId: { type: String, default: "" },
});

defineEmits(["select"]);
</script>

<template>
	<section class="landing-gallery landing-container" aria-label="Galeria do produto">
		<button
			v-for="item in items"
			:key="item.id"
			class="landing-gallery__item"
			:class="{ 'is-active': item.id === activeId, 'is-transparent-image': item.transparent }"
			type="button"
			:aria-label="`Visualizar ${item.alt}`"
			:aria-pressed="item.id === activeId"
			@click="$emit('select', item.id)"
		>
			<img :src="item.image" :alt="item.alt" loading="lazy" />
		</button>
	</section>
</template>
