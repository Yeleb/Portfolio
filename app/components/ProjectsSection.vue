<script setup>
const projects = [
  {
    title: "Vigiloo",
    description:
      "Capstone project: Duolingo-style platform that teaches non-technical users to identify and avoid scams, with lessons, quizzes and AI scammer simulations.",
    tech: ["Next.js", "TypeScript", "Supabase", "Tailwind CSS"],
    github: "https://github.com/sngu114/Vigiloo",
  },
  {
    title: "BrainScan AI",
    description:
      "Team web app that classifies brain tumors from MRI scans using a custom Convolutional Neural Network, showing heatmaps of the regions behind each prediction.",
    tech: ["Python", "PyTorch", "FastAPI", "Next.js"],
    github: "https://github.com/christixian/BrainScanAI_4444",
  },
  {
    title: "Music Social Media App",
    description:
      "Mobile app for sharing and discovering music. I led the front-end UI/UX, building profiles, navigation and in-app games.",
    tech: ["React Native", "TypeScript", "Firebase"],
    github: "https://github.com/CSC-3380-Spring-2025/Team-5",
  },
  {
    title: "C-Dialect Compiler",
    description:
      "Compiler for a custom C dialect that translates source code to MIPS assembly, covering the full pipeline from lexing to code generation.",
    tech: ["Java", "MIPS Assembly"],
    github: "https://github.com/Yeleb/Compiler-Final-Project",
  },
  {
    title: "Sendrr Webmail App",
    description:
      "Team webmail app built to find and fix security flaws, with vulnerable and secured versions side by side.",
    tech: ["Python", "Flask", "MySQL", "HTML/CSS"],
    github: "https://github.com/justinat0r/CSC2361Project",
  },
  {
    title: "Car Detailing Database",
    description:
      "Full-stack app for managing a car detailing business: customers, vehicles, services and appointment scheduling.",
    tech: ["Python", "Flask", "SQLite", "HTML/CSS"],
    github: "https://github.com/boug1e/CSC-4402",
  },
];
const showAll = ref(false);

function cardClass(index) {
  if (showAll.value || index < 3) return "";
  if (index < 4) return "hidden md:block";
  if (index < 6) return "hidden lg:block";
  return "hidden";
}
</script>

<template>
  <section id="projects" class="py-20">
    <div class="max-w-6xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-10">Projects</h2>

      <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <div
          v-for="(project, index) in projects"
          :key="project.title"
          :class="cardClass(index)"
        >
          <ProjectCard :project="project" />
        </div>
      </div>

      <div
        v-if="projects.length > 3"
        class="mt-10 flex justify-center"
        :class="[
          projects.length <= 4 && 'md:hidden',
          projects.length <= 6 && 'lg:hidden',
        ]"
      >
        <button
          class="inline-flex items-center gap-2 px-6 py-3 rounded-lg font-medium border border-purple-500 text-purple-300 hover:bg-purple-500/10 transition"
          @click="showAll = !showAll"
        >
          {{ showAll ? "Show less" : "View more projects" }}
          <Icon
            name="lucide:chevron-down"
            :class="showAll && 'rotate-180'"
            class="transition-transform"
          />
        </button>
      </div>
    </div>
  </section>
</template>
