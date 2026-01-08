<template>
  <section id="contact" class="py-24 bg-warm-white">
    <div class="max-w-6xl mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-16">
        <!-- Contact Info -->
        <div>
          <span class="inline-block px-4 py-2 bg-coffee-light/20 text-coffee rounded-full text-sm font-medium mb-6">
            Contact • <span class="font-lao">ຕິດຕໍ່ພວກເຮົາ</span>
          </span>
          <h2 class="font-serif text-4xl md:text-5xl font-bold text-coffee-dark mb-6">
            Visit Us<br>
            <span class="text-coffee font-lao">ມາພົບພວກເຮົາ</span>
          </h2>
          <p class="text-lg text-coffee/80 leading-relaxed mb-8">
            We'd love to see you! Come experience the warmth of Dao Coffee and enjoy a cup with us.
          </p>

          <div class="space-y-6">
            <!-- Address -->
            <div class="flex items-start gap-4">
              <div class="w-14 h-14 bg-coffee-light/20 rounded-2xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">📍</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark mb-1">Address</h4>
                <p class="text-coffee/70">123 Setthathirath Road</p>
                <p class="text-coffee/70">Vientiane, Laos</p>
              </div>
            </div>

            <!-- Hours -->
            <div class="flex items-start gap-4">
              <div class="w-14 h-14 bg-coffee-light/20 rounded-2xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">🕐</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark mb-1">Opening Hours</h4>
                <p class="text-coffee/70">Mon - Fri: 7:00 AM - 8:00 PM</p>
                <p class="text-coffee/70">Sat - Sun: 8:00 AM - 9:00 PM</p>
              </div>
            </div>

            <!-- Phone -->
            <div class="flex items-start gap-4">
              <div class="w-14 h-14 bg-coffee-light/20 rounded-2xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">📞</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark mb-1">Phone</h4>
                <p class="text-coffee/70">+856 20 76878346</p>
              </div>
            </div>

            <!-- Social -->
            <div class="flex items-start gap-4">
              <div class="w-14 h-14 bg-coffee-light/20 rounded-2xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">💬</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark mb-1">Social Media</h4>
                <div class="flex gap-4 mt-2">
                  <a href="#" class="w-10 h-10 bg-coffee rounded-xl flex items-center justify-center text-white hover:bg-coffee-dark transition-colors">
                    <span>f</span>
                  </a>
                  <a href="#" class="w-10 h-10 bg-coffee rounded-xl flex items-center justify-center text-white hover:bg-coffee-dark transition-colors">
                    <span>📷</span>
                  </a>
                  <a href="#" class="w-10 h-10 bg-coffee rounded-xl flex items-center justify-center text-white hover:bg-coffee-dark transition-colors">
                    <span>✉</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Map Placeholder -->
        <div class="relative">
          <div class="aspect-square md:aspect-auto md:h-full min-h-[400px] rounded-3xl overflow-hidden shadow-2xl bg-gradient-to-br from-cream-200 to-cream-300">
            <div class="absolute inset-0 flex items-center justify-center">
              <div class="text-center p-8">
                <span class="text-8xl">🗺️</span>
                <p class="font-serif text-xl text-coffee-dark mt-6">Location Map</p>
                <p class="text-coffee/70 mt-2">Vientiane, Laos</p>
                <a href="https://maps.google.com" target="_blank" class="inline-flex items-center gap-2 mt-6 px-6 py-3 bg-coffee text-white rounded-full font-medium hover:bg-coffee-dark transition-all">
                  Open in Maps
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
