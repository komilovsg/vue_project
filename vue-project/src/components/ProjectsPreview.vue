<template>
  <section id="projects" class="py-20 container mx-auto px-4">
    <h2
      class="text-4xl md:text-5xl font-bold text-center mb-12 text-gradient animate-slide-up"
    >
      Избранные Проекты
    </h2>
    <ProjectCarousel :projects="featuredProjects" :show-highlights="false" />
    <div class="text-center mt-12">
      <router-link
        to="/projects"
        class="inline-block px-8 py-3 glass-effect rounded-lg font-semibold hover:scale-105 transition-transform border border-white/20"
      >
        Посмотреть все проекты
      </router-link>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ProjectCarousel from './ProjectCarousel.vue'
import { projectsData } from '../data/projects'

const featuredProjects = ref(projectsData.slice(0, 4))
</script>

