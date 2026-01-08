<template>
  <section id="about" class="py-24 bg-warm-white">
    <div class="max-w-6xl mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-16 items-center">
        <!-- Image Side -->
        <div class="relative">
          <div class="relative aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl">
            <img 
              src="/hero-5.png" 
              alt="Bolaven Plateau Coffee Plantation" 
              class="absolute inset-0 w-full h-full object-cover"
            >
            <!-- Overlay -->
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-black/20 to-transparent"></div>
            <!-- Text Content -->
            <div class="absolute bottom-0 left-0 right-0 text-center text-white p-8">
              <p class="font-serif text-2xl">Bolaven Plateau</p>
              <p class="font-lao text-white/80 mt-2">ພູພຽງບໍລະເວນ</p>
            </div>
          </div>
          <!-- Accent Card -->
          <div class="absolute -bottom-8 -right-8 bg-cream-100 p-6 rounded-2xl shadow-xl">
            <p class="font-serif text-3xl font-bold text-coffee-dark">Since</p>
            <p class="font-serif text-4xl font-bold text-coffee">2020</p>
          </div>
        </div>

        <!-- Content Side -->
        <div>
          <span class="inline-block px-4 py-2 bg-coffee-light/20 text-coffee rounded-full text-sm font-medium mb-6">
            About Us • <span class="font-lao">ກ່ຽວກັບພວກເຮົາ</span>
          </span>
          <h2 class="font-serif text-4xl md:text-5xl font-bold text-coffee-dark mb-6">
            Our Story<br>
            <span class="text-coffee font-lao">ເລື່ອງຂອງພວກເຮົາ</span>
          </h2>
          <p class="text-lg text-coffee/80 leading-relaxed mb-6">
            Dao Coffee was born from a passion for Lao coffee culture. We source our premium 
            Arabica beans directly from local farmers in the Bolaven Plateau, ensuring 
            every cup tells the story of Laos.
          </p>
          <p class="font-lao text-lg text-coffee/80 leading-relaxed mb-8">
            ກາເຟດາວເກີດມາຈາກຄວາມຮັກໃນວັດທະນະທຳກາເຟລາວ. ພວກເຮົາຄັດເລືອກເມັດກາເຟ
            Arabica ຄຸນນະພາບສູງໂດຍກົງຈາກຊາວກະສິກອນໃນພູພຽງບໍລະເວນ.
          </p>
          
          <div class="grid grid-cols-2 gap-6">
            <div class="flex items-start gap-4">
              <div class="w-12 h-12 bg-coffee-light/20 rounded-xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">🌱</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark">Organic</h4>
                <p class="text-sm text-coffee/70">100% Natural beans</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="w-12 h-12 bg-coffee-light/20 rounded-xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">👨‍🌾</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark">Local Farmers</h4>
                <p class="text-sm text-coffee/70">Direct partnership</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="w-12 h-12 bg-coffee-light/20 rounded-xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">✨</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark">Fresh Roasted</h4>
                <p class="text-sm text-coffee/70">Daily small batches</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="w-12 h-12 bg-coffee-light/20 rounded-xl flex items-center justify-center flex-shrink-0">
                <span class="text-2xl">❤️</span>
              </div>
              <div>
                <h4 class="font-semibold text-coffee-dark">Made with Love</h4>
                <p class="text-sm text-coffee/70">Every single cup</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
