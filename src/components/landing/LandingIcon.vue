<script setup>
defineProps({
	name: { type: String, default: "arrow-right" },
	size: { type: [Number, String], default: 24 },
});
</script>

<template>
	<svg
		class="landing-icon"
		:width="size"
		:height="size"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="1.8"
		stroke-linecap="round"
		stroke-linejoin="round"
		aria-hidden="true"
	>
		<template v-if="name === 'cart'">
			<circle cx="9" cy="19" r="1.4" fill="currentColor" stroke="none" />
			<circle cx="18" cy="19" r="1.4" fill="currentColor" stroke="none" />
			<path d="M3 4h2l2.1 10.1a2 2 0 0 0 2 1.6h7.9a2 2 0 0 0 1.9-1.5L20.5 8H6" />
		</template>
		<template v-else-if="name === 'play'">
			<circle cx="12" cy="12" r="9.5" />
			<path d="m10 8 5 4-5 4V8Z" fill="currentColor" stroke="none" />
		</template>
		<template v-else-if="name === 'speaker'">
			<rect x="6" y="3" width="12" height="18" rx="2" />
			<circle cx="12" cy="9" r="2.2" />
			<circle cx="12" cy="16" r="1.4" fill="currentColor" stroke="none" />
		</template>
		<template v-else-if="name === 'amp'">
			<rect x="4" y="5" width="16" height="14" rx="2" />
			<path d="M7 9h10M8 14h.01M12 14h.01M16 14h.01" />
		</template>
		<template v-else-if="name === 'sliders'">
			<path d="M6 3v18M12 3v18M18 3v18" />
			<path d="M3 8h6M9 15h6M15 10h6" />
			<circle cx="6" cy="8" r="2" fill="currentColor" stroke="none" />
			<circle cx="12" cy="15" r="2" fill="currentColor" stroke="none" />
			<circle cx="18" cy="10" r="2" fill="currentColor" stroke="none" />
		</template>
		<template v-else-if="name === 'headphones' || name === 'headset'">
			<path d="M4 14v-2a8 8 0 0 1 16 0v2" />
			<path d="M4 14h3v5H5a1 1 0 0 1-1-1v-4ZM20 14h-3v5h2a1 1 0 0 0 1-1v-4Z" />
			<path v-if="name === 'headset'" d="M17 19h-3" />
		</template>
		<template v-else-if="name === 'wave'">
			<path d="M4 12h1M8 8v8M12 5v14M16 8v8M20 10v4" />
		</template>
		<template v-else-if="name === 'layers'">
			<path d="m12 3 9 5-9 5-9-5 9-5Z" />
			<path d="m4 12 8 4 8-4M4 16l8 4 8-4" />
		</template>
		<template v-else-if="name === 'coins'">
			<ellipse cx="8" cy="8" rx="4.5" ry="2.5" />
			<path d="M3.5 8v5c0 1.4 2 2.5 4.5 2.5s4.5-1.1 4.5-2.5V8" />
			<ellipse cx="16" cy="14" rx="4.5" ry="2.5" />
			<path d="M11.5 14v5c0 1.4 2 2.5 4.5 2.5s4.5-1.1 4.5-2.5v-5" />
		</template>
		<template v-else-if="name === 'whatsapp'">
			<circle cx="12" cy="12" r="8.35" />
			<path d="m6.3 18.1-1.2 2.5 2.8-1.1" />
			<path d="M9.2 8.2c.2-.2.5-.2.7.1l1 1.5c.2.3.2.6 0 .8l-.6.6c.6 1.1 1.5 2 2.6 2.6l.6-.6c.2-.2.5-.2.8 0l1.5 1c.3.2.3.5.1.7l-.5.7c-.3.4-.8.6-1.3.5-1.4-.3-3.2-1.3-4.7-2.8-1.5-1.5-2.5-3.3-2.8-4.7-.1-.5.1-1 .5-1.3l.7-.5Z" />
		</template>
		<template v-else>
			<path d="M5 12h13M13 6l6 6-6 6" />
		</template>
	</svg>
</template>
