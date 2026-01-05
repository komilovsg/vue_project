<template>
  <div class="pt-20 min-h-screen">
    <section class="container mx-auto px-4 py-20">
      <div class="max-w-4xl mx-auto">
        <h1
          class="text-5xl md:text-6xl font-bold mb-8 text-gradient text-center animate-slide-up"
        >
          О себе
        </h1>

        <div class="glass-effect rounded-2xl p-8 md:p-12 mb-12 animate-fade-in">
          <div class="prose prose-invert max-w-none">
            <p class="text-lg text-gray-300 leading-relaxed mb-6">
              Амбициозный и увлеченный Frontend-разработчик с опытом более 2 лет в создании
              эффективных и современных веб-решений. Постоянно расширяю знания в новейших
              инструментах и технологиях для разработки надежных приложений.
            </p>
            <p class="text-lg text-gray-300 leading-relaxed mb-6">
              Стремлюсь освоить полный технологический стек и перейти на уровень Full Stack
              Developer. Опыт включает работу с высоконагруженными проектами, внедрение новых
              технологий и менторство.
            </p>
          </div>
        </div>

        <h2
          class="text-3xl md:text-4xl font-bold mb-8 text-center text-gradient animate-slide-up"
          style="animation-delay: 0.2s"
        >
          Достижения
        </h2>

        <div class="grid md:grid-cols-3 gap-6 mb-12">
          <div
            v-for="(achievement, index) in achievements"
            :key="index"
            class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform animate-fade-in"
            :style="`animation-delay: ${index * 0.1}s`"
          >
            <div class="text-4xl mb-4">🏆</div>
            <h3 class="text-xl font-semibold mb-2 text-blue-400">{{ achievement.title }}</h3>
            <p class="text-gray-400">{{ achievement.description }}</p>
          </div>
        </div>

        <h2
          class="text-3xl md:text-4xl font-bold mb-8 text-center text-gradient animate-slide-up"
          style="animation-delay: 0.4s"
        >
          Образование
        </h2>

        <div class="glass-effect rounded-2xl p-8 mb-12 animate-fade-in">
          <h3 class="text-2xl font-semibold mb-2 text-white">
            Финансовый университет при Правительстве Российской Федерации
          </h3>
          <p class="text-gray-400 mb-4">2013 - 2018</p>
          <p class="text-gray-300">Бакалавр</p>
        </div>

        <h2
          class="text-3xl md:text-4xl font-bold mb-8 text-center text-gradient animate-slide-up"
          style="animation-delay: 0.6s"
        >
          Сертификаты
        </h2>

        <div class="grid md:grid-cols-2 gap-6 mb-12">
          <div
            v-for="(cert, index) in certificates"
            :key="index"
            class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform animate-fade-in"
            :style="`animation-delay: ${index * 0.1}s`"
          >
            <h3 class="text-xl font-semibold mb-2 text-blue-400">{{ cert.name }}</h3>
            <p class="text-gray-400">{{ cert.issuer }}</p>
            <p class="text-gray-500 text-sm mt-2">{{ cert.period }}</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const achievements = [
  {
    title: 'Проектное лидерство',
    description:
      'Выступал ведущим разработчиком критически важного внутреннего корпоративного проекта (ERP-системы) с полной ответственностью за успешный запуск.',
  },
  {
    title: 'Масштабирование обучения',
    description:
      'Организовал и провел комплексные курсы по Frontend-разработке, обучив и став ментором для более 6 групп (более 60 студентов).',
  },
  {
    title: 'Успешное менторство',
    description:
      'Руководил командой из 5 разработчиков в Alif Academy, приведя команду к 1-му месту среди всех участников.',
  },
]

const certificates = [
  {
    name: 'CS50W: CS50\'s Web Programming',
    issuer: 'Harvard University',
    period: '2025',
  },
  {
    name: 'Advanced React JS',
    issuer: 'META',
    period: '2025',
  },
  {
    name: 'Advanced JS',
    issuer: 'ALIF ACADEMY',
    period: '2024 - 2025',
  },
  {
    name: 'JavaScript & TypeScript',
    issuer: 'Humo lub',
    period: '2024 - 2025',
  },
  {
    name: 'Frontend lv1 | ProSkills React.JS',
    issuer: 'ILMHONA',
    period: '2023',
  },
]
</script>

