<template>
  <div
    class="music-card animate-in"
    @mousemove="handleMouseMove"
    @mouseleave="handleMouseLeave"
  >
    <!-- Card image -->
    <div class="card-image relative aspect-square">
      <img
        :src="cover"
        :alt="title"
        class="w-full h-full object-cover"
        loading="lazy"
      />

      <!-- Play overlay -->
      <div class="play-overlay">
        <button class="w-14 h-14 bg-gradient-to-br from-violet-500 to-pink-500 rounded-2xl flex items-center justify-center text-white text-2xl shadow-2xl hover:scale-110 transition-transform duration-300 play-btn-pulse">
          ▶
        </button>
      </div>

      <!-- Download button -->
      <button class="download-btn absolute top-4 right-4 w-10 h-10 bg-white/10 backdrop-blur-md rounded-xl flex items-center justify-center text-white border border-white/20 hover:bg-white/20 hover:border-white/40 transition-all duration-300">
        📥
      </button>

      <!-- Format badge -->
      <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-black/50 backdrop-blur-md text-xs text-white/80 font-medium border border-white/10">
        {{ format || 'MP3' }}
      </div>
    </div>

    <!-- Card content -->
    <div class="p-5">
      <div class="flex items-start justify-between gap-3 mb-2">
        <div class="flex-1 min-w-0">
          <h3 class="text-white font-semibold text-base mb-1 truncate leading-tight">
            {{ title }}
          </h3>
          <p class="text-white/50 text-sm truncate">
            {{ artist }}
          </p>
        </div>
        <button class="flex-shrink-0 w-8 h-8 rounded-lg bg-white/5 hover:bg-white/10 flex items-center justify-center text-white/50 hover:text-white transition-all duration-200">
          ♥
        </button>
      </div>

      <!-- Duration -->
      <div class="flex items-center text-xs text-white/40">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-3.5 w-3.5 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
        {{ duration || '3:45' }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  title: string
  artist: string
  cover: string
  format?: string
  duration?: string
}>()

const mouseX = ref('50%')
const mouseY = ref('50%')

const handleMouseMove = (e: MouseEvent) => {
  const rect = (e.currentTarget as HTMLElement).getBoundingClientRect()
  const x = ((e.clientX - rect.left) / rect.width) * 100
  const y = ((e.clientY - rect.top) / rect.height) * 100
  mouseX.value = `${x}%`
  mouseY.value = `${y}%`

  const card = e.currentTarget as HTMLElement
  card.style.setProperty('--mouse-x', mouseX.value)
  card.style.setProperty('--mouse-y', mouseY.value)
}

const handleMouseLeave = () => {
  const card = document.querySelector('.music-card:hover') as HTMLElement
  if (card) {
    card.style.setProperty('--mouse-x', '50%')
    card.style.setProperty('--mouse-y', '50%')
  }
}
</script>
