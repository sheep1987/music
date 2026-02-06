<template>
  <div class="min-h-screen pb-32">
    <Header />
    <main class="container py-8">
      <Hero />
      <MusicGrid />
    </main>
    <Player />
    <Footer />
  </div>
</template>

<script setup lang="ts">
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import MusicGrid from './components/MusicGrid.vue'
import Player from './components/Player.vue'
import Footer from './components/Footer.vue'
</script>