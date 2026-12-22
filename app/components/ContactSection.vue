<template>
  <section id="contact" class="py-20">
    <div class="max-w-6l mx-auto px-6">
      <div class="max-w-2xl mx-auto text-center rounded-2xl border border-purple-500/30 bg-zinc-900/60 p-10 shadow-[0_0_40px_rgba(168,85,247,0.15)]">
        <p class="text-purple-400 font-medium mb-2">Contact</p>
        <h2 class="text-3xl md:text-4xl font-bold mb-4">Let's work together</h2>
        <p class="text-lg text-zinc-300 mb-8">I'm looking for web developer opportunities in Baton Rouge. Whether you have
          a role, a project, or just want to connect, my inbox is open.</p>
          <div class="flex flex-wrap justify-center gap-4 mb-8">
          <a
            href="mailto:calebzeringue25@gmail.com"
            class="inline-flex items-center gap-2 px-6 py-3 rounded-lg font-medium bg-purple-600 hover:bg-purple-500 shadow-lg shadow-purple-500/40 hover:shadow-purple-500/70 transition"
          >
            <Icon name="lucide:mail" />
            Email me
          </a>

          <a
            href="/Caleb-Zeringue-Resume.pdf"
            download
            class="inline-flex items-center gap-2 px-6 py-3 rounded-lg font-medium border border-purple-500 text-purple-300 hover:bg-purple-500/10 transition"
          >
            <Icon name="lucide:download" />
            Download resume
          </a>
        </div>

        <div class="flex justify-center gap-6">
          <a
            v-for="social in socials"
            :key="social.label"
            :href="social.href"
            :aria-label="social.label"
            :target="social.external ? '_blank' : undefined"
            :rel="social.external ? 'noopener noreferrer' : undefined"
            class="text-2xl text-zinc-400 hover:text-purple-400 hover:drop-shadow-[0_0_8px_rgba(168,85,247,0.8)] transition"
          >
            <Icon :name="social.icon" />
          </a>
        </div>
      </div>
    </div>
  </section>
</template>