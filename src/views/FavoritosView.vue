<template>
  <div class="font-sans bg-white text-[#111111] min-h-screen">
    <div class="max-w-[1320px] mx-auto px-[18px] sm:px-8">

      <SiteHeader />

      <h1 class="text-2xl md:text-[32px] font-extrabold mt-8 mb-6">Mis favoritos</h1>

      <!-- Esqueleto de carga -->
      <div v-if="cargando" class="grid grid-cols-2 md:grid-cols-4 gap-5 md:gap-7 pb-16">
        <div v-for="n in 4" :key="n" class="flex flex-col gap-2.5">
          <div class="aspect-square bg-[#F4F4F4] rounded-[10px] animate-pulse"></div>
          <div class="h-4 w-4/5 bg-[#F0F0F0] rounded animate-pulse"></div>
          <div class="h-3 w-2/5 bg-[#F0F0F0] rounded animate-pulse"></div>
        </div>
      </div>

      <div v-else-if="error" class="py-20 text-center flex flex-col items-center gap-4">
        <div class="w-14 h-14 rounded-full bg-[#F7F7F7] flex items-center justify-center text-[#C2C2C2]">
          <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        </div>
        <p class="text-sm text-[#6A6A6A]">No pudimos cargar tus favoritos.</p>
        <button @click="cargarCatalogo" class="bg-black text-white font-bold text-sm px-6 py-3.5 rounded-full">Reintentar</button>
      </div>

      <!-- Sin favoritos -->
      <div v-else-if="productosFavoritos.length === 0" class="py-20 text-center flex flex-col items-center gap-4">
        <div class="w-14 h-14 rounded-full bg-[#F7F7F7] flex items-center justify-center text-[#C2C2C2]">
          <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/></svg>
        </div>
        <p class="text-sm text-[#6A6A6A] max-w-xs">Todavía no has guardado ningún producto. Toca el corazón en cualquier producto para agregarlo aquí.</p>
        <router-link to="/" class="bg-black text-white font-bold text-sm px-6 py-3.5 rounded-full mt-1">Ver catálogo</router-link>
      </div>

      <!-- Grid de favoritos -->
      <div v-else class="grid grid-cols-2 md:grid-cols-4 gap-5 md:gap-7 pb-16">
        <ProductoCard
          v-for="producto in productosFavoritos"
          :key="producto.id"
          :producto="producto"
          :categorias="categorias"
        />
      </div>

      <SiteFooter />

    </div>
  </div>
</template>

<script setup>
import { computed, onMounted } from 'vue'
import { useCatalogo } from '../composables/useCatalogo'
import { useFavoritos } from '../composables/useFavoritos'
import SiteHeader from '../components/SiteHeader.vue'
import SiteFooter from '../components/SiteFooter.vue'
import ProductoCard from '../components/ProductoCard.vue'

const { productos, categorias, cargando, error, cargarCatalogo } = useCatalogo()
const { idsFavoritos } = useFavoritos()

// El orden del grid sigue el orden en que se fueron marcando como favoritos
// (el más reciente primero), no el orden del catálogo.
const productosFavoritos = computed(() => {
  return [...idsFavoritos.value]
    .reverse()
    .map((id) => productos.value.find((p) => p.id === id))
    .filter(Boolean)
})

onMounted(() => cargarCatalogo())
</script>