<template>
  <div class="font-sans bg-white text-[#111111] min-h-screen">
    <div class="max-w-[1320px] mx-auto px-[18px] sm:px-8">

      <SiteHeader />

      <!-- Sin término de búsqueda: no venimos de un submit, sino de un link vacío -->
      <div v-if="!termino" class="py-24 flex flex-col items-center gap-4 text-center">
        <div class="w-16 h-16 rounded-full bg-[#F7F7F7] flex items-center justify-center text-[#C2C2C2]">
          <svg xmlns="http://www.w3.org/2000/svg" width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
        </div>
        <h1 class="text-xl font-extrabold">¿Qué estás buscando?</h1>
        <p class="text-sm text-[#6A6A6A] max-w-xs">
          Escribe el nombre de un producto en la barra de búsqueda de arriba.
        </p>
        <router-link to="/" class="bg-black text-white font-bold text-sm px-6 py-3.5 rounded-full">Volver al catálogo</router-link>
      </div>

      <template v-else>
        <div class="py-10">
          <h1 class="text-2xl font-extrabold">
            Resultados para "{{ termino }}"
          </h1>
          <p class="text-[13px] text-[#9A9A9A] mt-1">
            {{ cargando ? 'Buscando...' : `${resultados.length} producto${resultados.length === 1 ? '' : 's'} encontrado${resultados.length === 1 ? '' : 's'}` }}
          </p>
        </div>

        <div v-if="cargando" class="grid grid-cols-2 md:grid-cols-4 gap-5 md:gap-7 pb-16">
          <div v-for="n in 8" :key="n" class="flex flex-col gap-2.5">
            <div class="aspect-square bg-[#F4F4F4] rounded-[10px] animate-pulse"></div>
            <div class="h-4 w-4/5 bg-[#F0F0F0] rounded animate-pulse"></div>
            <div class="h-4 w-2/5 bg-[#F0F0F0] rounded animate-pulse"></div>
          </div>
        </div>

        <div v-else-if="error" class="py-20 text-center flex flex-col items-center gap-4">
          <div class="w-14 h-14 rounded-full bg-[#F7F7F7] flex items-center justify-center text-[#C2C2C2]">
            <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
          </div>
          <p class="text-sm text-[#6A6A6A]">No pudimos cargar el catálogo. Intenta de nuevo más tarde.</p>
        </div>

        <template v-else>
          <div v-if="resultados.length === 0" class="py-16 flex flex-col items-center gap-4 text-center">
            <div class="w-14 h-14 rounded-full bg-[#F7F7F7] flex items-center justify-center text-[#C2C2C2]">
              <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            </div>
            <p class="text-sm text-[#6A6A6A] max-w-xs">
              No encontramos productos que coincidan con "{{ termino }}". Intenta con otra palabra.
            </p>
            <router-link to="/" class="bg-black text-white font-bold text-sm px-6 py-3.5 rounded-full">Volver al catálogo</router-link>
          </div>

          <div v-else class="grid grid-cols-2 md:grid-cols-4 gap-5 md:gap-7 pb-16">
            <ProductoCard
              v-for="producto in resultados"
              :key="producto.id"
              :producto="producto"
              :categorias="categorias"
            />
          </div>
        </template>
      </template>

      <SiteFooter />

    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import { useCatalogo } from '../composables/useCatalogo'
import SiteHeader from '../components/SiteHeader.vue'
import SiteFooter from '../components/SiteFooter.vue'
import ProductoCard from '../components/ProductoCard.vue'

const route = useRoute()
const { productos, categorias, cargando, error, cargarCatalogo } = useCatalogo()

const termino = computed(() => route.query.q || '')

const resultados = computed(() => {
  if (!termino.value) return []
  const t = termino.value.toLowerCase()
  return productos.value.filter(p => p.nombre.toLowerCase().includes(t))
})

onMounted(cargarCatalogo)

// Si el usuario busca de nuevo estando ya en esta vista, vuelve a traer el
// catálogo solo si aún no se había cargado (cargarCatalogo ya es idempotente).
watch(() => route.query.q, cargarCatalogo)
</script>