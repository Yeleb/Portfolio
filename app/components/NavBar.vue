<script setup>
const links = [
  { label: "Projects", href: "#projects" },
  { label: "Skills", href: "#skills" },
  { label: "About", href: "#about" },
  { label: "Experience", href: "#experience" },
  { label: "Contact", href: "#contact" },
];

const menuOpen = ref(false);
</script>

<template>
  <header
    class="sticky top-0 bg-zinc-950/80 backdrop-blur border-b border-white/10"
  >
    <nav class="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
      <a href="#hero" class="text-2xl font-bold text-purple-400">CZ</a>
      <ul class="hidden md:flex gap-8">
        <li v-for="link in links" :key="link.href">
          <a
            :href="link.href"
            class="text-zinc-300 hover:text-purple-400 transition-colors"
            >{{ link.label }}</a
          >
        </li>
      </ul>
      <button
        class="md:hidden text-2xl"
        :ariel-label="menuOpen ? 'Close Menu' : 'Open Menu'"
        @click="menuOpen = !menuOpen"
      >
        <Icon :name="menuOpen ? 'lucide:x' : 'lucide:menu'" />
      </button>
    </nav>

    <ul v-if="menuOpen" class="md:hidden flex flex-col gap-4 px-6 pb-6">
      <li v-for="link in links" :key="link.href">
        <a
          :href="link.href"
          class="block text-lg text-zinc-300"
          @click="menuOpen = false"
        >
          {{ link.label }}
        </a>
      </li>
    </ul>
  </header>
</template>
