<script setup>
defineProps({
  project: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <article
    class="h-full flex flex-col rounded-xl border border-white/10 bg-zinc-900/60 p-6 transition duration-300 hover:-translate-y-1 hover:border-purple-500/50 hover:shadow-lg hover:shadow-purple-500/20"
  >
  <h3 class="text-xl font-semibold mb-2">{{ project.title }}</h3>
  <p class="text-zinc-400 mb-4 flex-grow">{{ project.description }}</p>
  <ul class="flex flex-wrap gap-2 mb-5">
    <li v-for="tech in project.tech" :key="tech" class="text-xs px-3 py-1 rounded-full bg-purple-500/10 text-purple-300">{{ tech }}</li>
  </ul>
  <a :href="project.github" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm text-zinc-300 hover:text-purple-400 transition-colors">
    <Icon name="simple-icons:github" />View on Github</a>
  </article>
</template>
