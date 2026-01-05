<template>
  <header
    class="fixed top-0 left-0 right-0 z-50 glass-effect transition-all duration-300"
    :class="{ 'shadow-lg': scrolled }"
  >
    <nav class="container mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <router-link
          to="/"
          class="text-2xl font-bold text-gradient hover:scale-105 transition-transform"
        >
          SK
        </router-link>

        <!-- Desktop Navigation -->
        <ul class="hidden md:flex items-center space-x-8">
          <li v-for="link in navLinks" :key="link.path">
            <router-link
              :to="link.path"
              class="text-gray-300 hover:text-white transition-colors relative group"
              active-class="text-white"
            >
              {{ link.name }}
              <span
                class="absolute bottom-0 left-0 w-0 h-0.5 bg-gradient-to-r from-blue-400 to-purple-500 group-hover:w-full transition-all duration-300"
              ></span>
            </router-link>
          </li>
        </ul>

        <!-- Mobile Menu Button -->
        <button
          @click="toggleMobileMenu"
          class="md:hidden text-white p-2"
          aria-label="Toggle menu"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              v-if="!mobileMenuOpen"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
            <path
              v-else
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </button>
      </div>

      <!-- Mobile Navigation -->
      <transition name="slide-down">
        <ul
          v-if="mobileMenuOpen"
          class="md:hidden mt-4 space-y-4 pb-4"
        >
          <li v-for="link in navLinks" :key="link.path">
            <router-link
              :to="link.path"
              @click="closeMobileMenu"
              class="block text-gray-300 hover:text-white transition-colors py-2"
              active-class="text-white font-semibold"
            >
              {{ link.name }}
            </router-link>
          </li>
        </ul>
      </transition>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const scrolled = ref(false)
const mobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Главная', path: '/' },
  { name: 'О себе', path: '/about' },
  { name: 'Проекты', path: '/projects' },
  { name: 'Контакты', path: '/contact' },
]

const handleScroll = () => {
  scrolled.value = window.scrollY > 20
}

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

