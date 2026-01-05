<template>
  <section id="about" class="py-20 container mx-auto px-4">
    <div class="max-w-4xl mx-auto">
      <h2
        class="text-4xl md:text-5xl font-bold text-center mb-12 text-gradient animate-slide-up"
      >
        О себе
      </h2>
      <div class="glass-effect rounded-2xl p-8 md:p-12 animate-fade-in">
        <p class="text-lg text-gray-300 leading-relaxed mb-6">
          Амбициозный и увлеченный Frontend-разработчик с опытом более 2 лет в создании
          эффективных и современных веб-решений. Постоянно расширяю знания в новейших инструментах
          и технологиях для разработки надежных приложений.
        </p>
        <p class="text-lg text-gray-300 leading-relaxed mb-6">
          Стремлюсь освоить полный технологический стек и перейти на уровень Full Stack Developer.
          Опыт включает работу с высоконагруженными проектами, внедрение новых технологий и
          менторство.
        </p>
        <div class="flex flex-wrap gap-4 mt-8">
          <div
            v-for="achievement in achievements"
            :key="achievement.title"
            class="flex-1 min-w-[200px] p-4 bg-gray-800/50 rounded-lg border border-gray-700 hover:border-blue-500 transition-colors"
          >
            <h3 class="text-xl font-semibold mb-2 text-blue-400">{{ achievement.title }}</h3>
            <p class="text-gray-400 text-sm">{{ achievement.description }}</p>
          </div>
        </div>
        <div class="mt-8 text-center">
          <router-link
            to="/about"
            class="inline-block px-6 py-3 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg font-semibold hover:scale-105 transition-transform"
          >
            Узнать больше
          </router-link>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const achievements = [
  {
    title: 'Проектное лидерство',
    description:
      'Ведущий разработчик критически важного внутреннего корпоративного проекта (ERP-системы)',
  },
  {
    title: 'Менторство',
    description: 'Обучил более 60 студентов, организовал курсы по Frontend-разработке',
  },
  {
    title: 'Командная работа',
    description: 'Руководил командой из 5 разработчиков, приведя к 1-му месту',
  },
]
</script>

