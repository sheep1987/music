<template>
  <section class="relative overflow-hidden mb-16 animate-in" style="animation-delay: 0.1s;">
    <!-- Animated background -->
    <div class="absolute inset-0 overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-br from-violet-900/20 via-transparent to-pink-900/20"></div>
      <!-- Floating orbs -->
      <div class="absolute -top-32 -left-32 w-96 h-96 bg-violet-500/20 rounded-full blur-3xl float" style="animation-delay: 0s;"></div>
      <div class="absolute -bottom-32 -right-32 w-96 h-96 bg-pink-500/20 rounded-full blur-3xl float" style="animation-delay: 1s;"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-64 h-64 bg-cyan-500/10 rounded-full blur-3xl float" style="animation-delay: 2s;"></div>
    </div>

    <!-- Content -->
    <div class="relative glass rounded-3xl p-8 md:p-12 lg:p-16">
      <div class="flex flex-col lg:flex-row items-center justify-between gap-12">
        <!-- Left content -->
        <div class="flex-1 text-center lg:text-left">
          <div class="flex items-center justify-center lg:justify-start space-x-4 mb-6">
            <div class="relative">
              <div class="w-20 h-20 bg-gradient-to-br from-violet-500 to-pink-500 rounded-2xl flex items-center justify-center text-white text-4xl shadow-2xl glow-violet">
                ♪
              </div>
              <div class="absolute -inset-2 bg-gradient-to-br from-violet-500/30 to-pink-500/30 rounded-2xl blur-xl -z-10"></div>
            </div>
            <div class="text-left">
              <h1 class="font-display text-3xl md:text-4xl lg:text-5xl font-bold text-white mb-2">
                1Music.cc
              </h1>
              <p class="text-sm md:text-base text-white/60 font-light tracking-wide">
                Koliis Music — 连接你的私有音乐库
              </p>
            </div>
          </div>

          <p class="text-lg md:text-xl text-white/80 mb-8 max-w-xl mx-auto lg:mx-0 font-light leading-relaxed">
            🎵 发现、收藏和下载你喜爱的音乐，构建专属于你的音乐世界。
          </p>

          <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 mb-6">
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              FLAC
            </div>
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              MP3
            </div>
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              AAC
            </div>
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              M4A
            </div>
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              WAV
            </div>
            <div class="px-4 py-2 rounded-full bg-white/5 border border-white/10 text-sm text-white/60">
              OGG
            </div>
          </div>

          <!-- Audio waveform decoration -->
          <div class="flex items-center justify-center lg:justify-start space-x-2 opacity-50">
            <div class="waveform paused">
              <div class="waveform-bar"></div>
              <div class="waveform-bar"></div>
              <div class="waveform-bar"></div>
              <div class="waveform-bar"></div>
              <div class="waveform-bar"></div>
            </div>
            <span class="text-xs text-white/40">Ready to play</span>
          </div>
        </div>

        <!-- Right content - CTA buttons -->
        <div class="flex flex-col sm:flex-row items-center gap-4">
          <a href="#" class="group relative overflow-hidden bg-black rounded-2xl px-8 py-4 transition-all duration-300 hover:scale-105 shadow-2xl">
            <div class="absolute inset-0 bg-gradient-to-r from-violet-600 to-pink-600 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
            <div class="relative flex items-center space-x-3">
              <span class="text-2xl">📱</span>
              <div class="text-left">
                <div class="text-xs text-white/60">Download on</div>
                <div class="text-white font-semibold">App Store</div>
              </div>
            </div>
          </a>
          <a href="#" class="group relative overflow-hidden bg-white/5 backdrop-blur-sm border border-white/10 rounded-2xl px-8 py-4 transition-all duration-300 hover:scale-105 hover:bg-white/10">
            <div class="flex items-center space-x-3">
              <span class="text-2xl">💻</span>
              <div class="text-left">
                <div class="text-xs text-white/60">Open in</div>
                <div class="text-white font-semibold">网页版</div>
              </div>
            </div>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// Hero component logic
</script>
