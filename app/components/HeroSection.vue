

<template>
  <section id="hero" class="min-h-[calc(100vh-4rem)] flex items-center">
    <div class="max-w-6xl mx-auto px-6 w-full">
      <p class="text-purple-400 font-medium mb-3">Hi, I'm</p>
      <h1 class="text-5xl md:text-7xl font-bold mb-4">Caleb Zeringue</h1>
      <h2 class="text-2xl md:text-3xl text-zinc-400 mb-6">Software Engineer</h2>
      <p class="max-w-xl text-lg text-zinc-300">
        Recent LSU Computer Science graduate in Baton Rouge. I enjoy building all kinds of projects from
        full-stack web apps to a compiler, and I'm always looking for the next thing to learn.
      </p>
      <div class="flex flex-wrap gap-4 mt-8">
        <a
          href="#projects"
          class="px-6 py-3 rounded-lg font-medium bg-purple-600 hover:bg-purple-500 shadow-lg shadow-purple-500/40 hover:shadow-purple-500/70 transition"
          >View My Work</a
        >
        <a
          href="#contact"
          class="px-6 py-3 rounded-lg font-medium border border-purple-500 text-purple-300 hover:bg-purple-500/10 transition"
        >
          Contact Me
        </a>
      </div>
      <div class="flex gap-6 mt-8">
        <a v-for="social in socials" :key="social.label" :href="social.href" :aria-label="social.label" :target="social.external ? 'noopener noreferrer' : undefined" class="text-2xl text-zinc-400 hover:text-purple-400 hover:drop-shadow-[0_0_8px_rgba(168,85,247,0.8)] transition">
            <Icon :name="social.icon" />
        </a>
      </div>
    </div>
  </section>
</template>
