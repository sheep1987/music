<template>
  <footer class="border-t border-white/5 py-12 relative overflow-hidden">
    <!-- Background glow -->
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute -bottom-64 -left-64 w-96 h-96 bg-violet-500/5 rounded-full blur-3xl"></div>
      <div class="absolute -bottom-64 -right-64 w-96 h-96 bg-pink-500/5 rounded-full blur-3xl"></div>
    </div>

    <div class="container relative">
      <div class="flex flex-col md:flex-row justify-between items-center space-y-6 md:space-y-0">
        <!-- Logo and tagline -->
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 bg-gradient-to-br from-violet-500 to-pink-500 rounded-xl flex items-center justify-center text-white text-lg">
            ♪
          </div>
          <div>
            <p class="text-white font-semibold text-lg">1Music.cc</p>
            <p class="text-white/40 text-xs">Koliis Music</p>
          </div>
        </div>

        <!-- Contact info -->
        <div class="flex items-center space-x-6">
          <a href="mailto:wzrzsrr@gmail.com" class="flex items-center space-x-2 text-white/50 hover:text-white transition-colors duration-300">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
            <span class="text-sm">wzrzsrr@gmail.com</span>
          </a>
        </div>

        <!-- Copyright -->
        <p class="text-white/30 text-xs">
          © 2025 1Music.cc all rights reserved
        </p>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
// Footer component logic
</script>
