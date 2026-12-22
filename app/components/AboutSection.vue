<script setup>
const courses = [
    'Web Programming', 
    'Database Management',
    'Software Systems Development',
    'Software Quality & Testing',
    'Artificial Intelligence',
    'Cybersecurity & Cyber Defense',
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
            I studied Computer Science at LSU with a concentration in Software Engineering.
            Throughout college I've worked with many different teams on all kinds of projects which taught me 
            how to collaborate, communicate, and build on other people's code. Doing solo projects has also taught me 
            the importance of figuring things out on my own and seeing project through from start to finish. 
          </p>
          <p>
            I currently work as an Oyster Cook at French Market Bistro in Baton Rouge, where I've been working for the past
            few years, starting as a busser. Outside of work, I enjoy activities like playing soccer with friends, 
            cooking, and woodworking with my dad. 
          </p>
          <p>
            Currently I'm looking for a team where I can keep learning, take on real projects, and grow as an engineer.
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