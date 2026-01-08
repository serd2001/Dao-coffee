<template>
  <footer class="bg-coffee-dark text-white py-16">
    <div class="max-w-6xl mx-auto px-6">
      <div class="grid md:grid-cols-4 gap-12 mb-12">
        <!-- Brand -->
        <div class="md:col-span-2">
          <div class="flex items-center gap-3 mb-6">
            <div class="w-12 h-12 bg-gradient-to-br from-coffee-light to-coffee rounded-full flex items-center justify-center">
              <span class="text-white text-2xl">☕</span>
            </div>
            <div>
              <h3 class="font-serif text-2xl font-semibold">Dao Coffee</h3>
              <p class="font-lao text-white/60 text-sm">ກາເຟດາວລາວ</p>
            </div>
          </div>
          <p class="text-white/70 leading-relaxed max-w-md mb-6">
            Experience the authentic taste of Laos. Premium coffee from the Bolaven Plateau, 
            crafted with love for your perfect cup.
          </p>
          <div class="flex gap-4">
            <a href="#" class="w-10 h-10 bg-white/10 rounded-xl flex items-center justify-center hover:bg-coffee-light transition-colors">
              <span>f</span>
            </a>
            <a href="#" class="w-10 h-10 bg-white/10 rounded-xl flex items-center justify-center hover:bg-coffee-light transition-colors">
              <span>📷</span>
            </a>
            <a href="#" class="w-10 h-10 bg-white/10 rounded-xl flex items-center justify-center hover:bg-coffee-light transition-colors">
              <span>✉</span>
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="font-semibold text-lg mb-6">Quick Links</h4>
          <ul class="space-y-4">
            <li><a href="#home" class="text-white/70 hover:text-coffee-light transition-colors">Home</a></li>
            <li><a href="#about" class="text-white/70 hover:text-coffee-light transition-colors">About</a></li>
            <li><a href="#menu" class="text-white/70 hover:text-coffee-light transition-colors">Menu</a></li>
            <li><a href="#contact" class="text-white/70 hover:text-coffee-light transition-colors">Contact</a></li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div>
          <h4 class="font-semibold text-lg mb-6">Contact</h4>
          <ul class="space-y-4 text-white/70">
            <li class="flex items-start gap-3">
              <span>📍</span>
              <span>123 Setthathirath Rd, Vientiane</span>
            </li>
            <li class="flex items-start gap-3">
              <span>📞</span>
              <span>+856 20 76878346</span>
            </li>
            <li class="flex items-start gap-3">
              <span>✉️</span>
              <span>daocoffee@gmail.com</span>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="border-t border-white/10 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-white/50 text-sm">
          © 2024 Dao Coffee Laos. All rights reserved.
        </p>
        <p class="text-white/50 text-sm">
          Made with ❤️ in Laos
        </p>
      </div>
    </div>
  </footer>
</template>
