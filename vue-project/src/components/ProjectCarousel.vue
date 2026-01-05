<template>
  <div class="relative">
    <swiper
      :modules="modules"
      :slides-per-view="3"
      :space-between="20"
      :pagination="{ clickable: true }"
      :autoplay="projects.length > 1 ? { delay: 5000, disableOnInteraction: false } : false"
      :loop="projects.length > 1"
      :effect="'slide'"
      class="project-swiper cursor-grab"
    >
      <swiper-slide v-for="(project, index) in projects" :key="index">
        <div class="glass-effect scale-85 rounded-xl p-4 md:p-5 transition-transform">
          <div class="flex flex-col gap-4">
            <div class="flex-1">
              <div class="flex items-center gap-2 mb-3">
                <h3 class="text-xl md:text-2xl font-bold text-white">
                  {{ project.title }}
                </h3>
                <span
                  v-if="project.company"
                  class="px-2 py-1 bg-blue-500/20 text-blue-300 rounded-full text-xs"
                >
                  {{ project.company }}
                </span>
              </div>
              <p class="text-gray-400 text-sm mb-3">{{ project.period }}</p>
              <p class="text-gray-300 text-sm leading-relaxed mb-4 line-clamp-3">{{ project.description }}</p>
              <div class="flex flex-wrap gap-1.5 mb-4">
                <span
                  v-for="skill in project.skills.slice(0, 6)"
                  :key="skill"
                  class="px-2 py-1 bg-gray-800 rounded-full text-xs text-gray-300"
                >
                  {{ skill }}
                </span>
                <span
                  v-if="project.skills.length > 6"
                  class="px-2 py-1 bg-gray-800 rounded-full text-xs text-gray-400"
                >
                  +{{ project.skills.length - 6 }}
                </span>
              </div>
              <div v-if="showHighlights && project.highlights && project.highlights.length > 0" class="space-y-1.5">
                <h4 class="text-base font-semibold text-blue-400 mb-1.5">Ключевые особенности:</h4>
                <ul class="list-disc list-inside text-gray-400 space-y-0.5 text-sm">
                  <li v-for="highlight in project.highlights.slice(0, 3)" :key="highlight" class="line-clamp-1">
                    {{ highlight }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </swiper-slide>
    </swiper>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Pagination, Autoplay } from 'swiper/modules'
import 'swiper/css'
import 'swiper/css/pagination'

interface Project {
  title: string
  company?: string
  period: string
  description: string
  skills: string[]
  highlights?: string[]
}

const props = defineProps<{
  projects: Project[]
  showHighlights?: boolean
}>()

const showHighlights = props.showHighlights ?? true

const modules = ref([Pagination, Autoplay])
</script>

<style scoped>
.project-swiper {
  padding-bottom: 2.5rem;
}

.project-swiper :deep(.swiper-pagination) {
  bottom: 0;
}

.project-swiper :deep(.swiper-pagination-bullet) {
  background: rgb(75, 85, 99);
  opacity: 1;
  width: 8px;
  height: 8px;
  transition: all 0.3s;
}

.project-swiper :deep(.swiper-pagination-bullet-active) {
  background: rgb(59, 130, 246);
  width: 32px;
  border-radius: 4px;
}

.project-swiper :deep(.swiper-pagination-bullet:hover) {
  background: rgb(107, 114, 128);
}
</style>
