<template>
  <div class="pt-20 min-h-screen">
    <section class="container mx-auto px-4 py-20">
      <div class="max-w-4xl mx-auto">
        <h1
          class="text-5xl md:text-6xl font-bold mb-12 text-gradient text-center animate-slide-up"
        >
          Связаться со мной
        </h1>

        <div class="grid md:grid-cols-2 gap-8 mb-12">
          <!-- Contact Info -->
          <div class="space-y-6 animate-fade-in">
            <div class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform">
              <div class="flex items-center gap-4 mb-4">
                <div class="w-12 h-12 bg-blue-500/20 rounded-lg flex items-center justify-center">
                  <svg class="w-6 h-6 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                    />
                  </svg>
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-white">Email</h3>
                  <a
                    href="mailto:komilovsg@gmail.com"
                    class="text-gray-400 hover:text-blue-400 transition-colors"
                  >
                    komilovsg@gmail.com
                  </a>
                </div>
              </div>
            </div>

            <div class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform">
              <div class="flex items-center gap-4 mb-4">
                <div class="w-12 h-12 bg-purple-500/20 rounded-lg flex items-center justify-center">
                  <svg class="w-6 h-6 text-purple-400" fill="currentColor" viewBox="0 0 24 24">
                    <path
                      d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"
                    />
                  </svg>
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-white">LinkedIn</h3>
                  <a
                    href="https://www.linkedin.com/in/komilovsg/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="text-gray-400 hover:text-blue-400 transition-colors"
                  >
                    linkedin.com/in/komilovsg
                  </a>
                </div>
              </div>
            </div>

            <div class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform">
              <div class="flex items-center gap-4 mb-4">
                <div class="w-12 h-12 bg-pink-500/20 rounded-lg flex items-center justify-center">
                  <svg class="w-6 h-6 text-pink-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
                    />
                  </svg>
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-white">Телефон</h3>
                  <a
                    href="tel:+992944088887"
                    class="text-gray-400 hover:text-blue-400 transition-colors"
                  >
                    +992 944 088887
                  </a>
                </div>
              </div>
            </div>

            <div class="glass-effect rounded-xl p-6 hover:scale-105 transition-transform">
              <div class="flex items-center gap-4 mb-4">
                <div class="w-12 h-12 bg-green-500/20 rounded-lg flex items-center justify-center">
                  <svg class="w-6 h-6 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                    />
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                    />
                  </svg>
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-white">Местоположение</h3>
                  <p class="text-gray-400">Dushanbe, Tajikistan</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <div class="glass-effect rounded-xl p-8 animate-fade-in" style="animation-delay: 0.2s">
            <h2 class="text-2xl font-bold mb-6 text-white">Отправить сообщение</h2>
            <form @submit.prevent="handleSubmit" class="space-y-4">
              <div>
                <label for="name" class="block text-sm font-medium text-gray-300 mb-2">
                  Имя
                </label>
                <input
                  id="name"
                  v-model="form.name"
                  type="text"
                  required
                  class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg text-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                  placeholder="Ваше имя"
                />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium text-gray-300 mb-2">
                  Email
                </label>
                <input
                  id="email"
                  v-model="form.email"
                  type="email"
                  required
                  class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg text-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                  placeholder="your@email.com"
                />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium text-gray-300 mb-2">
                  Сообщение
                </label>
                <textarea
                  id="message"
                  v-model="form.message"
                  required
                  rows="5"
                  class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg text-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent resize-none"
                  placeholder="Ваше сообщение..."
                ></textarea>
              </div>
              <button
                type="submit"
                class="w-full px-6 py-3 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg font-semibold hover:scale-105 transition-transform disabled:opacity-50 disabled:cursor-not-allowed"
                :disabled="isSubmitting"
              >
                {{ isSubmitting ? 'Отправка...' : 'Отправить' }}
              </button>
            </form>
            <p v-if="submitMessage" class="mt-4 text-center" :class="submitMessageType === 'success' ? 'text-green-400' : 'text-red-400'">
              {{ submitMessage }}
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: '',
})

const isSubmitting = ref(false)
const submitMessage = ref('')
const submitMessageType = ref<'success' | 'error'>('success')

const handleSubmit = async () => {
  isSubmitting.value = true
  submitMessage.value = ''

  // Simulate form submission
  setTimeout(() => {
    submitMessage.value = 'Спасибо за ваше сообщение! Я свяжусь с вами в ближайшее время.'
    submitMessageType.value = 'success'
    form.value = { name: '', email: '', message: '' }
    isSubmitting.value = false

    // Clear message after 5 seconds
    setTimeout(() => {
      submitMessage.value = ''
    }, 5000)
  }, 1000)
}
</script>

