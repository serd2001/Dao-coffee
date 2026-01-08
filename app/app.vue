<template>
  <div class="font-sans antialiased text-coffee-dark bg-warm-white">
    <Navbar />
    <main>
      <Hero />
      <About />
      <Menu />
      <Contact />
    </main>
    <Footer />
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', system-ui, sans-serif;
}

::selection {
  background-color: #D4A574;
  color: white;
}
</style>
