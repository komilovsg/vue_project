<template>
  <div class="pt-20 min-h-screen">
    <section class="container mx-auto px-4 py-20">
      <h1
        class="text-5xl md:text-6xl font-bold mb-12 text-gradient text-center animate-slide-up"
      >
        Мои Проекты
      </h1>

      <!-- Projects Grid -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mb-12">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          class="glass-effect rounded-2xl p-6 hover:scale-105 transition-all duration-300 cursor-pointer group animate-fade-in"
          :style="`animation-delay: ${index * 0.1}s`"
          @click="selectedProject = project"
        >
          <div class="flex items-start justify-between mb-4">
            <h3 class="text-2xl font-bold text-white group-hover:text-blue-400 transition-colors">
              {{ project.title }}
            </h3>
            <span
              v-if="project.company"
              class="px-3 py-1 bg-blue-500/20 text-blue-300 rounded-full text-xs"
            >
              {{ project.company }}
            </span>
          </div>
          <p class="text-gray-400 text-sm mb-4">{{ project.period }}</p>
          <p class="text-gray-300 mb-4 line-clamp-3">{{ project.description }}</p>
          <div class="flex flex-wrap gap-2 mb-4">
            <span
              v-for="skill in project.skills.slice(0, 4)"
              :key="skill"
              class="px-2 py-1 bg-gray-800 rounded text-xs text-gray-400"
            >
              {{ skill }}
            </span>
            <span
              v-if="project.skills.length > 4"
              class="px-2 py-1 bg-gray-800 rounded text-xs text-gray-400"
            >
              +{{ project.skills.length - 4 }}
            </span>
          </div>
          <div class="flex items-center text-blue-400 text-sm group-hover:gap-2 transition-all">
            <span>Подробнее</span>
            <svg
              class="w-4 h-4 transform group-hover:translate-x-1 transition-transform"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M9 5l7 7-7 7"
              />
            </svg>
          </div>
        </div>
      </div>

      <!-- Project Carousel for Featured -->
      <div class="mb-12">
        <h2
          class="text-3xl md:text-4xl font-bold mb-8 text-center text-gradient animate-slide-up"
        >
          Избранные Проекты
        </h2>
        <ProjectCarousel :projects="featuredProjects" />
      </div>
    </section>

    <!-- Project Detail Modal -->
    <div
      v-if="selectedProject"
      class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 animate-fade-in"
      @click.self="selectedProject = null"
    >
      <div
        class="glass-effect rounded-2xl p-8 max-w-4xl max-h-[90vh] overflow-y-auto animate-slide-up"
      >
        <div class="flex items-start justify-between mb-6">
          <div>
            <h2 class="text-3xl font-bold text-white mb-2">{{ selectedProject.title }}</h2>
            <p class="text-gray-400">{{ selectedProject.period }}</p>
            <span
              v-if="selectedProject.company"
              class="inline-block mt-2 px-3 py-1 bg-blue-500/20 text-blue-300 rounded-full text-sm"
            >
              {{ selectedProject.company }}
            </span>
          </div>
          <button
            @click="selectedProject = null"
            class="text-gray-400 hover:text-white transition-colors"
            aria-label="Close"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>

        <p class="text-gray-300 leading-relaxed mb-6">
          {{ selectedProject.fullDescription || selectedProject.description }}
        </p>

        <div v-if="selectedProject.highlights" class="mb-6">
          <h3 class="text-xl font-semibold text-blue-400 mb-3">Ключевые особенности:</h3>
          <ul class="list-disc list-inside text-gray-300 space-y-2">
            <li v-for="highlight in selectedProject.highlights" :key="highlight">
              {{ highlight }}
            </li>
          </ul>
        </div>

        <div class="mb-6">
          <h3 class="text-xl font-semibold text-blue-400 mb-3">Технологии:</h3>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="skill in selectedProject.skills"
              :key="skill"
              class="px-3 py-1 bg-gray-800 rounded-full text-sm text-gray-300"
            >
              {{ skill }}
            </span>
          </div>
        </div>

        <div v-if="selectedProject.website" class="mt-6">
          <a
            :href="selectedProject.website"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-6 py-3 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg font-semibold hover:scale-105 transition-transform"
          >
            Посетить сайт
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"
              />
            </svg>
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import ProjectCarousel from '../components/ProjectCarousel.vue'
import { projectsData, type Project } from '../data/projects'

const projects = ref(projectsData)
const selectedProject = ref<Project | null>(null)

const featuredProjects = computed(() => projectsData.slice(0, 3))
</script>

