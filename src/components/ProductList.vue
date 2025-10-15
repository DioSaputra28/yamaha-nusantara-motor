<script setup lang="ts">
import { products } from '../data/product'
import ProductCard from './ProductCard.vue'
</script>

<template>
  <section id="daftar-motor" class="py-16 lg:py-24 bg-slate-50">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12 lg:mb-16">
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-[#0F172A] mb-4">
          Daftar Motor
        </h2>
        <p class="text-lg text-slate-600 max-w-2xl mx-auto">
          Pilihan motor Yamaha terlengkap dengan harga terbaik untuk Anda
        </p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
        />
      </div>
    </div>
  </section>
</template>
