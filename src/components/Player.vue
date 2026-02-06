<template>
  <div class="player">
    <div class="container">
      <div class="flex flex-col md:flex-row items-center justify-between gap-4 py-4">
        <!-- Left: Song info -->
        <div class="flex items-center space-x-4 w-full md:w-auto">
          <div class="relative w-14 h-14 rounded-2xl overflow-hidden shadow-2xl group">
            <img
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=music%20album%20cover%20blue%20abstract&image_size=square"
              alt="Current song"
              class="w-full h-full object-cover"
            />
            <div class="absolute inset-0 bg-gradient-to-br from-violet-500/30 to-pink-500/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
          <div class="min-w-0">
            <h4 class="text-white font-semibold text-sm truncate mb-0.5">Current Song</h4>
            <p class="text-white/50 text-xs truncate">Artist Name</p>
          </div>
          <button class="flex-shrink-0 w-8 h-8 rounded-lg bg-white/5 hover:bg-white/10 flex items-center justify-center text-white/50 hover:text-white transition-all duration-200">
            ♥
          </button>
        </div>

        <!-- Center: Controls -->
        <div class="flex-1 max-w-xl w-full">
          <div class="flex flex-col items-center space-y-3">
            <!-- Control buttons -->
            <div class="flex items-center space-x-4">
              <button class="control-btn w-10 h-10 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
              </button>
              <button class="control-btn w-10 h-10 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M6 6h2v12H6zm3.5 6l8.5 6V6z" />
                </svg>
              </button>
              <button class="play-btn">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M8 5v14l11-7z" />
                </svg>
              </button>
              <button class="control-btn w-10 h-10 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M6 18l8.5-6L6 6v12zM16 6v12h2V6h-2z" />
                </svg>
              </button>
              <button class="control-btn w-10 h-10 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
              </button>
            </div>

            <!-- Progress bar -->
            <div class="w-full flex items-center space-x-3">
              <span class="text-xs text-white/50 font-mono">0:00</span>
              <div class="progress-bar flex-1">
                <div class="progress-fill" style="width: 35%;"></div>
              </div>
              <span class="text-xs text-white/50 font-mono">3:45</span>
            </div>
          </div>
        </div>

        <!-- Right: Volume & settings -->
        <div class="flex items-center space-x-4 w-full md:w-auto justify-end">
          <div class="flex items-center space-x-2">
            <button class="control-btn w-8 h-8 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
              </svg>
            </button>
            <div class="volume-slider hidden sm:block">
              <div class="volume-fill" style="width: 70%;"></div>
            </div>
          </div>
          <button class="control-btn w-8 h-8 rounded-lg flex items-center justify-center text-white/50 hover:text-white transition-colors">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// Player component logic
</script>
