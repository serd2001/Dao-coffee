<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-warm-white/95 backdrop-blur-md border-b border-cream-200">
    <div class="max-w-6xl mx-auto px-6 py-4">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 bg-gradient-to-br from-coffee-light to-coffee rounded-full flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
            <span class="text-white text-xl">☕</span>
          </div>
          <div>
            <h1 class="font-serif text-xl font-semibold text-coffee-dark">Dao Coffee</h1>
            <p class="font-lao text-xs text-coffee/70 -mt-1">ກາເຟດາວລາວ</p>
          </div>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#home" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Home</a>
          <a href="#about" class="text-coffee hover:text-coffee-dark transition-colors font-medium">About</a>
          <a href="#menu" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Menu</a>
          <a href="#contact" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Contact</a>
        </div>

        <!-- CTA Button -->
        <a href="#menu" class="hidden md:inline-flex px-6 py-2.5 bg-coffee text-white rounded-full font-medium hover:bg-coffee-dark transition-all hover:shadow-lg">
          Order Now
        </a>

        <!-- Mobile Menu Button -->
        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-coffee-dark">
          <svg v-if="!isMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
          <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden mt-4 pb-4 border-t border-cream-200 pt-4">
        <div class="flex flex-col gap-4">
          <a href="#home" @click="isMenuOpen = false" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Home</a>
          <a href="#about" @click="isMenuOpen = false" class="text-coffee hover:text-coffee-dark transition-colors font-medium">About</a>
          <a href="#menu" @click="isMenuOpen = false" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Menu</a>
          <a href="#contact" @click="isMenuOpen = false" class="text-coffee hover:text-coffee-dark transition-colors font-medium">Contact</a>
          <a href="#menu" class="px-6 py-2.5 bg-coffee text-white rounded-full font-medium text-center hover:bg-coffee-dark transition-all">
            Order Now
          </a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
const isMenuOpen = ref(false)
</script>
