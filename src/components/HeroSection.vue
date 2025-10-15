<script setup lang="ts">
const scrollToSection = (id: string) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <section id="beranda" class="pt-24 lg:pt-32 pb-16 lg:pb-24 bg-white">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-2 gap-12 items-center">
        <div class="space-y-6 lg:space-y-8">
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-[#0F172A] leading-tight">
            Yamaha Nusantara Motor
          </h1>
          <p class="text-lg sm:text-xl text-slate-600 leading-relaxed">
            Dealer resmi Yamaha dengan unit lengkap, harga bersaing, dan layanan purna jual terpercaya. Wujudkan impian berkendara Anda bersama kami.
          </p>
          <div class="flex flex-col sm:flex-row gap-4">
            <button
              @click="scrollToSection('daftar-motor')"
              class="bg-[#8B1E1E] text-white px-8 py-4 rounded-lg hover:bg-[#701414] transition-colors font-semibold text-lg focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
            >
              Lihat Daftar Motor
            </button>
            <button
              @click="scrollToSection('kontak')"
              class="border-2 border-[#8B1E1E] text-[#8B1E1E] px-8 py-4 rounded-lg hover:bg-[#8B1E1E] hover:text-white transition-colors font-semibold text-lg focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
            >
              Lokasi & Kontak
            </button>
          </div>
        </div>

        <div class="hidden lg:block">
          <div class="relative">
            <div class="absolute inset-0 bg-[#8B1E1E] opacity-5 rounded-3xl transform rotate-3"></div>
            <img
              src="https://images.pexels.com/photos/2116475/pexels-photo-2116475.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Motor Yamaha"
              class="relative rounded-2xl shadow-2xl w-full h-auto object-cover"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
