<script setup lang="ts">
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="bg-[#0F172A] text-white py-8">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
        <p class="text-slate-300 text-sm text-center sm:text-left">
          © {{ currentYear }} Yamaha Nusantara Motor. Semua hak cipta dilindungi.
        </p>

        <div class="flex items-center gap-6">
          <a
            href="#"
            class="text-slate-300 hover:text-white transition-colors text-sm focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-[#0F172A] rounded px-2 py-1"
          >
            Kebijakan Privasi
          </a>
          <a
            href="#"
            class="text-slate-300 hover:text-white transition-colors text-sm focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-[#0F172A] rounded px-2 py-1"
          >
            Syarat Layanan
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>
