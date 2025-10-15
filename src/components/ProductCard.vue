<script setup lang="ts">
import type { Product } from '../types/product'

const props = defineProps<{
  product: Product
}>()

const formatPrice = (price: number): string => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  }).format(price)
}

const scrollToContact = () => {
  const element = document.getElementById('kontak')
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

const whatsappMessage = encodeURIComponent(
  `Halo, saya tertarik dengan ${props.product.name}. Bisa minta info lebih lanjut?`
)
const whatsappUrl = `https://wa.me/6281234567890?text=${whatsappMessage}`
</script>

<template>
  <div class="bg-white rounded-xl border border-slate-200 overflow-hidden hover:shadow-lg transition-shadow duration-300">
    <div class="aspect-[4/3] overflow-hidden bg-slate-100">
      <img
        :src="product.image"
        :alt="product.name"
        class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
      />
    </div>

    <div class="p-6 space-y-4">
      <div>
        <h3 class="text-2xl font-bold text-[#0F172A] mb-2">{{ product.name }}</h3>
        <div class="flex items-center gap-4 text-sm text-slate-600">
          <span class="flex items-center gap-1">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
            {{ product.cc }} cc
          </span>
          <span class="px-3 py-1 bg-slate-100 rounded-full font-medium">
            {{ product.typeLabel }}
          </span>
        </div>
      </div>

      <p class="text-slate-600 text-sm leading-relaxed">{{ product.description }}</p>

      <div class="pt-4 border-t border-slate-200">
        <p class="text-3xl font-bold text-[#8B1E1E] mb-4">
          {{ formatPrice(product.price) }}
        </p>

        <div class="flex flex-col sm:flex-row gap-3">
          <button
            @click="scrollToContact"
            class="flex-1 bg-slate-100 text-slate-700 px-4 py-3 rounded-lg hover:bg-slate-200 transition-colors font-semibold focus:outline-none focus:ring-2 focus:ring-slate-400 focus:ring-offset-2"
          >
            Tanya Stok
          </button>
          <a
            :href="whatsappUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex-1 bg-[#8B1E1E] text-white px-4 py-3 rounded-lg hover:bg-[#701414] transition-colors font-semibold text-center focus:outline-none focus:ring-2 focus:ring-[#8B1E1E] focus:ring-offset-2"
          >
            WhatsApp
          </a>
        </div>
      </div>
    </div>
  </div>
</template>
