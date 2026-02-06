<template>
  <section class="mb-16 animate-in" style="animation-delay: 0.2s;">
    <div class="flex items-center justify-between mb-8">
      <h2 class="text-2xl font-display font-bold text-white">
        <span class="gradient-text">Music Library</span>
      </h2>
      <div class="flex items-center space-x-2 text-white/40 text-sm">
        <span>{{ musicList.length }} songs</span>
      </div>
    </div>
    <div class="music-grid">
      <MusicCard
        v-for="(music, index) in musicList"
        :key="music.id"
        :title="music.title"
        :artist="music.artist"
        :cover="music.cover"
        :format="music.format"
        :duration="music.duration"
        :style="{ animationDelay: `${index * 0.05 + 0.3}s` }"
      />
    </div>
  </section>
</template>

<script setup lang="ts">
import MusicCard from './MusicCard.vue'
import { musicList } from '../data/musicData'
</script>
