<template>
  <section id="menu" class="py-24 bg-cream-100">
    <div class="max-w-6xl mx-auto px-6">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <span class="inline-block px-4 py-2 bg-coffee-light/20 text-coffee rounded-full text-sm font-medium mb-6">
          Our Menu • <span class="font-lao">ເມນູຂອງພວກເຮົາ</span>
        </span>
        <h2 class="font-serif text-4xl md:text-5xl font-bold text-coffee-dark mb-4">
          Signature Drinks
        </h2>
        <p class="text-lg text-coffee/70 max-w-2xl mx-auto">
          Discover our handcrafted coffee drinks made with love and the finest Lao beans
        </p>
      </div>

      <!-- Menu Grid -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- Menu Item 1: Espresso -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-espresso.png" 
              alt="Dao Espresso" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Dao Espresso</h3>
              <p class="font-lao text-coffee/60 text-sm">ເອັສເປຣສໂຊດາວ</p>
            </div>
            <span class="text-xl font-bold text-coffee">15K</span>
          </div>
          <p class="text-coffee/70 text-sm">Rich and bold single shot of pure Lao coffee essence</p>
        </div>

        <!-- Menu Item 2: Latte -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-latte.png" 
              alt="Lao Latte" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Lao Latte</h3>
              <p class="font-lao text-coffee/60 text-sm">ລາເຕ້ລາວ</p>
            </div>
            <span class="text-xl font-bold text-coffee">25K</span>
          </div>
          <p class="text-coffee/70 text-sm">Smooth espresso with creamy steamed milk</p>
        </div>

        <!-- Menu Item 3: Mocha -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-mocha.png" 
              alt="Mocha Dao" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Mocha Dao</h3>
              <p class="font-lao text-coffee/60 text-sm">ໂມຄ້າດາວ</p>
            </div>
            <span class="text-xl font-bold text-coffee">30K</span>
          </div>
          <p class="text-coffee/70 text-sm">Coffee meets chocolate in perfect harmony</p>
        </div>

        <!-- Menu Item 4: Honey Coffee -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-honey.png" 
              alt="Honey Coffee" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Honey Coffee</h3>
              <p class="font-lao text-coffee/60 text-sm">ກາເຟນ້ຳເຜິ້ງ</p>
            </div>
            <span class="text-xl font-bold text-coffee">28K</span>
          </div>
          <p class="text-coffee/70 text-sm">Sweet local honey blended with smooth coffee</p>
        </div>

        <!-- Menu Item 5: Iced Coffee -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-iced.png" 
              alt="Iced Dao" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Iced Dao</h3>
              <p class="font-lao text-coffee/60 text-sm">ກາເຟເຢັນດາວ</p>
            </div>
            <span class="text-xl font-bold text-coffee">22K</span>
          </div>
          <p class="text-coffee/70 text-sm">Refreshing cold brew over ice</p>
        </div>

        <!-- Menu Item 6: Matcha Latte -->
        <div class="bg-warm-white rounded-3xl p-6 shadow-lg hover:shadow-2xl transition-all hover:-translate-y-2 group">
          <div class="aspect-square rounded-2xl overflow-hidden mb-6">
            <img 
              src="/menu-matcha.png" 
              alt="Matcha Latte" 
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            >
          </div>
          <div class="flex justify-between items-start mb-3">
            <div>
              <h3 class="font-serif text-xl font-semibold text-coffee-dark">Matcha Latte</h3>
              <p class="font-lao text-coffee/60 text-sm">ຊາຂຽວລາເຕ້</p>
            </div>
            <span class="text-xl font-bold text-coffee">28K</span>
          </div>
          <p class="text-coffee/70 text-sm">Premium matcha with creamy milk</p>
        </div>
      </div>

      <!-- View Full Menu -->
      <div class="text-center mt-12">
        <a href="#" class="inline-flex items-center gap-2 px-8 py-4 border-2 border-coffee text-coffee rounded-full font-semibold hover:bg-coffee hover:text-white transition-all">
          View Full Menu
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>
