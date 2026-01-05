<template>
  <section class="min-h-screen flex items-center justify-center relative overflow-hidden">
    <!-- Animated Background -->
    <div class="absolute inset-0 overflow-hidden">
      <div
        class="absolute w-96 h-96 bg-blue-500/20 rounded-full blur-3xl -top-48 -left-48 animate-pulse"
      ></div>
      <div
        class="absolute w-96 h-96 bg-purple-500/20 rounded-full blur-3xl top-1/2 -right-48 animate-pulse"
        style="animation-delay: 1s"
      ></div>
      <div
        class="absolute w-96 h-96 bg-pink-500/20 rounded-full blur-3xl -bottom-48 left-1/2 animate-pulse"
        style="animation-delay: 2s"
      ></div>
    </div>

    <div class="container mx-auto px-4 relative z-10">
      <div class="text-center animate-fade-in">
        <h1
          class="text-5xl md:text-7xl font-bold mb-6 animate-slide-up"
          style="animation-delay: 0.2s"
        >
          Привет, я
          <span class="text-gradient">Шахрон Комилов</span>
        </h1>
        <p
          class="text-xl md:text-2xl text-gray-300 mb-4 animate-slide-up"
          style="animation-delay: 0.4s"
        >
          Frontend Разработчик
        </p>
        <p
          class="text-lg md:text-xl text-gray-400 mb-8 max-w-2xl mx-auto animate-slide-up"
          style="animation-delay: 0.6s"
        >
          Создаю современные и эффективные веб-решения с использованием React, Next.js, Vue.js и
          других передовых технологий
        </p>
        <!-- Scroll Indicator -->
         <div class="flex justify-center items-center">
          <div
          class="bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce hidden md:block flex"
          style="animation-delay: 1s"
        >
          <svg
            class="w-6 h-6 text-gray-400"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M19 14l-7 7m0 0l-7-7m7 7V3"
            />
          </svg>
        </div>
        </div>
        <div
          class="flex flex-col sm:flex-row gap-4 justify-center mt-6 md:mt-10 animate-slide-up"
          style="animation-delay: 0.8s"
        >
          <router-link
            to="/projects"
            class="px-8 py-3 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg font-semibold hover:scale-105 transition-transform shadow-lg hover:shadow-xl"
          >
            Мои Проекты
          </router-link>
          <router-link
            to="/contact"
            class="px-8 py-3 glass-effect rounded-lg font-semibold hover:scale-105 transition-transform border border-white/20"
          >
            Связаться со мной
          </router-link>
        </div>


      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// Hero component logic
</script>

