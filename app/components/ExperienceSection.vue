<script setup>
const jobs = [
  {
    role: 'Oyster Cook',
    company: 'French Market Bistro',
    location: 'Baton Rouge, LA',
    dates: 'Aug 2022 – Present',
    points: [
      'Promoted from busser to dishwasher to oyster cook based on performance and reliability, often covering all three roles in one shift.',
      'Work with front- and back-of-house teams to keep service smooth during busy rushes.',
    ],
  },
  {
    role: 'Co-Founder',
    company: 'Bayou Detailing LLC',
    location: 'Baton Rouge, LA',
    dates: 'Apr 2022 – Jul 2022',
    points: [
      'Co-founded a car detailing business offering interior and exterior cleaning.',
      'Scheduled appointments and worked directly with customers to understand their needs.',
    ],
  },
  {
    role: 'Cashier',
    company: 'Rouses Market',
    location: 'Prairieville, LA',
    dates: 'Mar 2021 – Dec 2021',
    points: [
      'Provided friendly, efficient customer service and was trusted to cover stocking and front counter.',
    ],
  },
]
</script>

<template>
  <section id="experience" class="py-20">
    <div class="max-w-6xl mx-auto px-6">
      <h2 class="text-3xl font-bold mb-10">Experience</h2>

      <ol class="relative border-l border-white/10 ml-2 space-y-10">
        <li v-for="job in jobs" :key="job.company" class="relative pl-8">
          <span
            class="absolute -left-[5px] top-2 w-2.5 h-2.5 rounded-full bg-purple-500 shadow-[0_0_10px_rgba(168,85,247,0.8)]"
          ></span>

          <p class="text-sm text-purple-400 mb-1">{{ job.dates }}</p>
          <h3 class="text-xl font-semibold">{{ job.role }}</h3>
          <p class="text-zinc-400 mb-3">{{ job.company }} · {{ job.location }}</p>

          <ul class="list-disc list-inside space-y-1 text-zinc-300">
            <li v-for="point in job.points" :key="point">{{ point }}</li>
          </ul>
        </li>
      </ol>
    </div>
  </section>
</template>