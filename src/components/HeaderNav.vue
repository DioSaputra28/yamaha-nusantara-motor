<script setup lang="ts">
import { ref } from 'vue'

defineProps<{
  scrolled: boolean
}>()

const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const scrollToSection = (id: string) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
    mobileMenuOpen.value = false
  }
}

const whatsappUrl = 'https://wa.me/6281234567890?text=Halo%2C%20saya%20ingin%20bertanya%20tentang%20motor%20Yamaha'
</script>

<template>
  <header
    class="fixed top-0 left-0 right-0 z-50 bg-white transition-shadow duration-300"
    :class="{ 'shadow-md': scrolled }"
  >
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 lg:h-20">
        <div class="flex-shrink-0">
          <button
            @click="scrollToSection('beranda')"
            class="text-xl lg:text-2xl font-bold text-[#8B1E1E] hover:text-[#701414] transition-colors focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2 rounded px-2 py-1"
          >
            Yamaha Nusantara Motor
          </button>
        </div>

        <nav class="hidden lg:flex items-center space-x-8">
          <button
            @click="scrollToSection('beranda')"
            class="text-slate-700 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2 rounded px-3 py-2"
          >
            Beranda
          </button>
          <button
            @click="scrollToSection('daftar-motor')"
            class="text-slate-700 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2 rounded px-3 py-2"
          >
            Daftar Motor
          </button>
          <button
            @click="scrollToSection('kontak')"
            class="text-slate-700 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2 rounded px-3 py-2"
          >
            Kontak
          </button>
          <a
            :href="whatsappUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="bg-[#8B1E1E] text-white px-6 py-2.5 rounded-lg hover:bg-[#701414] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            Hubungi Kami
          </a>
        </nav>

        <button
          @click="toggleMobileMenu"
          class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          :aria-label="mobileMenuOpen ? 'Tutup menu' : 'Buka menu'"
          :aria-expanded="mobileMenuOpen"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
            aria-hidden="true"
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
    </div>

    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="mobileMenuOpen"
        class="lg:hidden border-t border-slate-200 bg-white"
      >
        <nav class="px-4 py-4 space-y-2">
          <button
            @click="scrollToSection('beranda')"
            class="block w-full text-left px-4 py-3 rounded-lg text-slate-700 hover:bg-slate-100 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            Beranda
          </button>
          <button
            @click="scrollToSection('daftar-motor')"
            class="block w-full text-left px-4 py-3 rounded-lg text-slate-700 hover:bg-slate-100 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            Daftar Motor
          </button>
          <button
            @click="scrollToSection('kontak')"
            class="block w-full text-left px-4 py-3 rounded-lg text-slate-700 hover:bg-slate-100 hover:text-[#8B1E1E] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            Kontak
          </button>
          <a
            :href="whatsappUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="block w-full text-center bg-[#8B1E1E] text-white px-6 py-3 rounded-lg hover:bg-[#701414] transition-colors font-medium focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            Hubungi Kami
          </a>
        </nav>
      </div>
    </transition>
  </header>
</template>
