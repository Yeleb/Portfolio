<script setup>
const skillGroups = [
  {
    title: "Frontend",
    skills: [{ name: 'HTML', icon: 'skill-icons:html' },
      { name: 'CSS', icon: 'skill-icons:css' },
      { name: 'JavaScript', icon: 'skill-icons:javascript' },
      { name: 'TypeScript', icon: 'skill-icons:typescript' },
      { name: 'Vue', icon: 'skill-icons:vuejs-dark' },
      { name: 'Nuxt', icon: 'skill-icons:nuxtjs-dark' },
      { name: 'React', icon: 'skill-icons:react-dark' },
      { name: 'Next.js', icon: 'skill-icons:nextjs-dark' },
      { name: 'Tailwind', icon: 'skill-icons:tailwindcss-dark' },],
  },
  {
    title: 'Backend',
    skills: [{ name: 'Python', icon: 'skill-icons:python-dark' },
      { name: 'Java', icon: 'skill-icons:java-dark' },
      { name: 'Flask', icon: 'skill-icons:flask-dark' },
      { name: 'FastAPI', icon: 'skill-icons:fastapi' },
    ],
  },
  {
    title: 'Database',
    skills: [{ name: 'PostgreSQL', icon: 'skill-icons:postgresql-dark' },
      { name: 'Supabase', icon: 'skill-icons:supabase-dark' },
      { name: 'MySQL', icon: 'skill-icons:mysql-dark' },
      { name: 'Firebase', icon: 'logos:firebase-icon' },
      { name: 'SQLite', icon: 'skill-icons:sqlite' },
    ],
  },
  {
    title: 'Tools',
    skills: [{ name: 'Git', icon: 'skill-icons:git' },
      { name: 'GitHub', icon: 'skill-icons:github-dark' },
      { name: 'Vercel', icon: 'skill-icons:vercel-dark' },
      { name: 'Linux', icon: 'skill-icons:linux-dark' },
    ]
  }
];
</script>


<template>
<section id="skills" class="py-20">
  <div class="max-w-6xl mx-auto px-6">
    <h2 class="text-3xl font-bold mb-10">Skills</h2>
    <div class="grid gap-6 md:grid-cols-2">
      <div v-for="group in skillGroups" :key="group.title" class="rounded-xl border border-white/10 bg-zinc-900/60 p-6">
        <h3 class="text-xl font-semibold mb-5">{{ group.title }}</h3>
        <ul class="flex flex-wrap gap-5">
          <li v-for="skill in group.skills" :key="skill.name" class="group flex flex-col items-center gap-2 w-16">
            <Icon :name="skill.icon" class="text-4xl transition duration-300 group-hover:-translate-y-1 group-hover:drop-shadow-[0_0_10px_rgba(168,85,247,0.8)]" />
            <span class="text-xs text-zinc-400 group-hover:text-purple-300 transition-colors">
              {{ skill.name }}
            </span>
          </li>
        </ul>
      </div>
    </div>
  </div>
</section>
</template>
