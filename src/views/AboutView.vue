<template>
  <!-- Header -->
  <section class="py-20 px-6 bg-[#4a5560] text-center">
    <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Rencontre</p>
    <h1 class="font-sans text-5xl md:text-6xl font-bold uppercase text-white">À propos</h1>
  </section>

  <!-- Bio -->
  <section class="py-24 px-6 bg-[#f0ede8]">
    <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-16 items-center">
      <!-- Photo placeholder -->
      <div class="relative">
        <div class="aspect-[3/4] bg-[#dce8ed] flex items-center justify-center">
          <div class="text-center">
            <div class="w-24 h-24 rounded-full bg-[#7a9aaa]/20 mx-auto mb-4 flex items-center justify-center">
              <svg class="w-10 h-10 text-[#7a9aaa]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z" />
              </svg>
            </div>
            <p class="font-sans text-sm text-[#7a9aaa]">Photo de Gloria</p>
          </div>
        </div>
        <div class="absolute -bottom-4 -right-4 w-32 h-32 border-2 border-[#7a9aaa] -z-10"></div>
      </div>

      <!-- Texte -->
      <div>
        <div class="w-10 h-1 bg-[#7a9aaa] mb-6"></div>
        <h2 class="font-sans text-4xl font-bold uppercase text-[#4a5560] mb-2">Gloria</h2>
        <p class="font-sans text-xs tracking-widest uppercase text-[#7a9aaa] mb-8">Professeure de yoga certifiée</p>
        <div class="font-sans font-light text-[#4a5560] leading-relaxed space-y-4">
          <p>
            Passionnée de yoga depuis plus de dix ans, Gloria a découvert cette discipline lors d'un séjour en Inde et en a fait sa vocation. Après des années de pratique personnelle intensive, elle s'est formée auprès des meilleurs enseignants pour transmettre cet art à son tour.
          </p>
          <p>
            Sa pédagogie est à la fois rigoureuse et bienveillante : elle croit que chaque corps est unique et mérite une attention personnalisée. Que vous soyez débutant ou pratiquant confirmé, elle vous accompagne avec patience et enthousiasme.
          </p>
          <p>
            Ses cours mêlent tradition et modernité, en s'appuyant sur les textes fondateurs du yoga tout en s'adaptant aux réalités du monde contemporain.
          </p>
        </div>
        <div class="mt-8">
          <RouterLink to="/contact"
            class="inline-block bg-[#e8821e] text-white font-sans font-semibold text-xs tracking-widest uppercase px-8 py-3 hover:bg-[#cf7018] transition-colors">
            Prendre rendez-vous
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <!-- Certifications -->
  <section class="py-20 px-6 bg-[#dce8ed]">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-14">
        <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-3">Formation</p>
        <h2 class="font-sans text-4xl font-bold uppercase text-[#4a5560]">Certifications</h2>
      </div>
      <div class="grid md:grid-cols-3 gap-6">
        <div
          v-for="cert in certifications"
          :key="cert.title"
          class="bg-white border border-[#b8cdd6] p-8 text-center hover:border-[#7a9aaa] transition-colors"
        >
          <div class="w-12 h-12 rounded-full bg-[#7a9aaa]/15 mx-auto mb-5 flex items-center justify-center">
            <span class="text-[#7a9aaa] font-serif text-xl">{{ cert.icon }}</span>
          </div>
          <h3 class="font-sans font-bold text-sm text-[#4a5560] mb-2 tracking-wide uppercase">{{ cert.title }}</h3>
          <p class="font-sans text-xs font-light text-[#7a9aaa] leading-relaxed">{{ cert.detail }}</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Citation -->
  <section class="py-20 px-6 bg-[#4a5560] text-center">
    <div class="max-w-2xl mx-auto">
      <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-6">Philosophie</p>
      <blockquote class="font-serif text-3xl md:text-4xl font-light italic text-white leading-relaxed">
        "Le yoga n'est pas une performance. C'est une conversation entre vous et votre corps."
      </blockquote>
      <p class="font-sans text-sm text-[#7a9aaa] mt-6">— Gloria</p>
    </div>
  </section>
</template>

<script setup>
const certifications = [
  {
    icon: '✦',
    title: 'RYT 200 — Yoga Alliance',
    detail: 'Formation internationale de 200h, Mysore, Inde — 2016',
  },
  {
    icon: '✦',
    title: 'RYT 500 — Yoga Alliance',
    detail: 'Approfondissement 300h, spécialisation Yin Yoga — 2019',
  },
  {
    icon: '✦',
    title: 'Pranayama & Méditation',
    detail: 'Certification Breathwork & Mindfulness, Paris — 2022',
  },
]
</script>
