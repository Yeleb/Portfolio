<script setup>
const courses = [
    'Web Programming', 
    'Database Management',
    'Software Systems Development',
    'Software Quality & Testing',
    'Artificial Intelligence',
    'Cyber Security & Cyber Defense',
    'Advanced Data Structures & Algorithms',

]
</script>


<template>
  <section id="about" class="py-20">
    <div class="max-w-6xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-10">About</h2>

      <div class="grid gap-10 lg:grid-cols-5">
        <div class="lg:col-span-3 space-y-4 text-lg text-zinc-300">
          <p>
            I'm a software engineer from Baton Rouge and a recent LSU graduate with a
            B.S. in Computer Science, concentrating in Software Engineering. In school
            I built everything from full-stack web apps to a compiler, and I found I
            enjoy building things people actually see and use.
          </p>
          <p>
            Outside of code, I've spent the last few years at French Market Bistro,
            working my way up from busser to oyster cook. It taught me to stay calm
            during busy rushes, juggle multiple tasks, and work as part of a team.
          </p>
          <p>
            Right now I'm focused on web development: learning Vue, Nuxt and Tailwind
            CSS, and building this site along the way.
          </p>
        </div>

        <div class="lg:col-span-2 rounded-xl border border-white/10 bg-zinc-900/60 p-6 h-fit">
          <div class="flex items-center gap-3 mb-4">
            <Icon name="lucide:graduation-cap" class="text-2xl text-purple-400" />
            <h3 class="text-xl font-semibold">Education</h3>
          </div>

          <p class="font-medium">Louisiana State University</p>
          <p class="text-zinc-400">B.S. Computer Science, Software Engineering</p>
          <p class="text-zinc-500 text-sm mb-5">Graduated December 2026</p>

          <p class="text-sm text-zinc-400 mb-2">Relevant courses</p>
          <ul class="flex flex-wrap gap-2">
            <li
              v-for="course in courses"
              :key="course"
              class="text-xs px-3 py-1 rounded-full bg-purple-500/10 text-purple-300"
            >
              {{ course }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>