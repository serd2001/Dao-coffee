<template>
  <section id="home" class="relative min-h-screen flex items-center overflow-hidden">
    <!-- Background Images Slider -->
    <div class="absolute inset-0 z-0">
      <TransitionGroup name="slide">
        <div
          v-for="(slide, index) in slides"
          :key="slide.id"
          v-show="currentSlide === index"
          class="absolute inset-0"
        >
          <img 
            :src="slide.image" 
            :alt="slide.alt" 
            class="w-full h-full object-cover"
          >
          <!-- Dark Overlay -->
          <div class="absolute inset-0 bg-black/50"></div>
        </div>
      </TransitionGroup>
    </div>

    <!-- Content -->
    <div class="relative z-10 max-w-6xl mx-auto px-6 py-32 text-center">
      <!-- Badge -->
      <span class="inline-block px-5 py-2.5 bg-white/10 backdrop-blur-sm text-white/90 rounded-full text-sm font-medium mb-8 border border-white/20">
        ☕ Premium Lao Coffee from Bolaven Plateau
      </span>

      <!-- Main Headline -->
      <h1 class="font-serif text-5xl md:text-6xl lg:text-7xl font-bold text-white leading-tight mb-6">
        Dao Coffee Laos
      </h1>
      
      <!-- Lao Text -->
      <p class="font-lao text-3xl md:text-4xl text-coffee-light mb-6 font-medium">
        ກາເຟດາວລາວ
      </p>

      <!-- Subtitle -->
      <p class="text-lg md:text-xl text-white/80 max-w-2xl mx-auto mb-10 leading-relaxed">
        Experience the authentic taste of Laos. Our handpicked Arabica beans bring you 
        the perfect blend of tradition and quality.
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-wrap justify-center gap-4">
        <a href="#menu" class="px-10 py-4 bg-white text-coffee-dark rounded-full font-semibold hover:bg-cream-100 transition-all hover:shadow-xl hover:-translate-y-1">
          Try it Now
        </a>
      </div>
    </div>

    <!-- Navigation Arrows -->
    <button 
      @click="prevSlide" 
      class="hidden md:flex absolute left-6 top-1/2 -translate-y-1/2 z-20 w-14 h-14 rounded-full bg-white/10 backdrop-blur-sm border border-white/20 items-center justify-center text-white hover:bg-white/20 transition-all"
    >
      <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
      </svg>
    </button>
    <button 
      @click="nextSlide" 
      class="hidden md:flex absolute right-6 top-1/2 -translate-y-1/2 z-20 w-14 h-14 rounded-full bg-white/10 backdrop-blur-sm border border-white/20 items-center justify-center text-white hover:bg-white/20 transition-all"
    >
      <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
      </svg>
    </button>

    <!-- Slide Indicators -->
    <div class="absolute bottom-20 left-1/2 -translate-x-1/2 z-20 flex gap-3">
      <button
        v-for="(slide, index) in slides"
        :key="slide.id"
        @click="goToSlide(index)"
        :class="[
          'w-3 h-3 rounded-full transition-all',
          currentSlide === index 
            ? 'bg-white w-8' 
            : 'bg-white/40 hover:bg-white/60'
        ]"
      ></button>
    </div>

    <!-- Scroll Indicator -->
    <div class="absolute bottom-6 left-1/2 -translate-x-1/2 z-10">
      <a href="#about" class="flex flex-col items-center text-white/60 hover:text-white transition-colors">
        <span class="text-xs mb-2">Scroll</span>
        <div class="w-6 h-10 border-2 border-white/40 rounded-full flex justify-center pt-2">
          <div class="w-1.5 h-3 bg-white/60 rounded-full animate-bounce"></div>
        </div>
      </a>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const slides = [
  { id: 1, image: '/hero-bg.png', alt: 'Coffee package with beans' },
  { id: 2, image: '/hero-2.png', alt: 'Latte art in cozy cafe' },
  { id: 3, image: '/hero-3.png', alt: 'Barista making coffee' },
  { id: 4, image: '/hero-4.png', alt: 'Fresh coffee beans' },
  { id: 5, image: '/hero-5.png', alt: 'Coffee plantation Bolaven' },
]

const currentSlide = ref(0)
let autoSlideInterval = null

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length
}

const goToSlide = (index) => {
  currentSlide.value = index
}

// Auto-slide every 5 seconds
onMounted(() => {
  autoSlideInterval = setInterval(nextSlide, 5000)
})

onUnmounted(() => {
  if (autoSlideInterval) clearInterval(autoSlideInterval)
})
</script>

<style scoped>
/* Slide Transitions */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.8s ease-in-out;
}

.slide-enter-from {
  opacity: 0;
  transform: scale(1.1);
}

.slide-leave-to {
  opacity: 0;
}
</style>
