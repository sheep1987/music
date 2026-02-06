<template>
  <header class="header-glass sticky top-0 z-50">
    <div class="container">
      <div class="flex items-center justify-between py-4">
        <!-- Logo -->
        <div class="flex items-center space-x-3">
          <a href="/" class="flex items-center space-x-3 group">
            <div class="relative">
              <div class="w-10 h-10 bg-gradient-to-br from-violet-500 to-pink-500 rounded-xl flex items-center justify-center text-white text-lg transition-all duration-300 group-hover:scale-110 group-hover:shadow-lg group-hover:shadow-violet-500/30">
                ♪
              </div>
            </div>
            <span class="text-xl font-display font-bold text-white group-hover:text-violet-400 transition-colors duration-300">
              1Music.cc
            </span>
          </a>
        </div>

        <!-- Search bar -->
        <div class="flex-1 max-w-md mx-8 hidden md:block">
          <div class="relative group">
            <input
              type="text"
              placeholder="搜索音乐、艺人、专辑..."
              class="search-input w-full px-5 py-3 rounded-xl text-white placeholder-white/40 outline-none"
            />
            <div class="absolute right-4 top-1/2 -translate-y-1/2 text-white/40 group-hover:text-violet-400 transition-colors duration-300">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </div>
          </div>
        </div>

        <!-- Navigation -->
        <div class="flex items-center space-x-2">
          <!-- Songs dropdown -->
          <div class="relative hidden lg:block">
            <button class="flex items-center space-x-2 px-4 py-2.5 rounded-xl text-white/70 hover:text-white hover:bg-white/5 transition-all duration-300">
              <span class="text-sm font-medium">Songs</span>
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 transition-transform duration-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div class="absolute top-full left-0 mt-2 w-48 dropdown-menu rounded-xl overflow-hidden opacity-0 invisible transform -translate-y-2 transition-all duration-300 hover-trigger">
              <a href="#" class="block px-5 py-3 text-white/70 hover:text-white hover:bg-white/5 transition-all duration-200 text-sm">
                All Songs
              </a>
              <a href="#" class="block px-5 py-3 text-white/70 hover:text-white hover:bg-white/5 transition-all duration-200 text-sm">
                Popular
              </a>
              <a href="#" class="block px-5 py-3 text-white/70 hover:text-white hover:bg-white/5 transition-all duration-200 text-sm">
                New Releases
              </a>
              <a href="#" class="block px-5 py-3 text-white/70 hover:text-white hover:bg-white/5 transition-all duration-200 text-sm">
                Top Charts
              </a>
            </div>
          </div>

          <!-- User profile -->
          <button class="relative w-10 h-10 rounded-xl bg-gradient-to-br from-violet-500/20 to-pink-500/20 border border-white/10 flex items-center justify-center hover:scale-105 transition-all duration-300 group">
            <span class="text-lg">👤</span>
            <div class="absolute -bottom-0.5 -right-0.5 w-3 h-3 bg-gradient-to-br from-violet-500 to-pink-500 rounded-full border-2 border-[#0a0a0f]"></div>
          </button>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
// Header component logic
</script>

<style scoped>
.hover-trigger:hover .dropdown-menu {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}
</style>
