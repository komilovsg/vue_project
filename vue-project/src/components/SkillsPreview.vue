<template>
  <section id="skills" class="py-20 container mx-auto px-4">
    <h2
      class="text-4xl md:text-5xl font-bold text-center mb-12 text-gradient animate-slide-up"
    >
      Навыки и Технологии
    </h2>
    <div class="max-w-6xl mx-auto">
      <div
        v-for="(category, index) in skillCategories"
        :key="category.name"
        class="mb-8 animate-fade-in"
        :style="`animation-delay: ${index * 0.1}s`"
      >
        <h3 class="text-2xl font-semibold mb-4 text-blue-400">{{ category.name }}</h3>
        <div class="flex flex-wrap gap-3">
          <div
            v-for="skill in category.skills"
            :key="skill"
            class="px-4 py-2 glass-effect rounded-lg hover:scale-110 transition-transform cursor-default"
          >
            {{ skill }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const skillCategories = [
  {
    name: 'Frontend Frameworks',
    skills: ['React.js', 'Next.js', 'Vue.js', 'React Native'],
  },
  {
    name: 'Языки программирования',
    skills: ['JavaScript', 'TypeScript', 'HTML', 'CSS'],
  },
  {
    name: 'State Management',
    skills: ['Redux', 'Zustand', 'MobX'],
  },
  {
    name: 'Стилизация',
    skills: ['Tailwind CSS', 'SCSS', 'SASS', 'styled-components'],
  },
  {
    name: 'Backend & API',
    skills: ['Node.js', 'Express', 'REST API', 'GraphQL'],
  },
  {
    name: 'Инструменты',
    skills: ['Git', 'Yarn', 'Vite', 'Webpack', 'Figma'],
  },
]
</script>

