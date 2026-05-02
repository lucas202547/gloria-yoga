<template>
  <!-- ═══ HERO ════════════════════════════════════════════════════════ -->
  <section class="min-h-[80vh] flex flex-col md:flex-row bg-[#f0ede8]">
    <!-- Colonne texte -->
    <div class="flex-1 flex flex-col justify-center px-10 md:px-16 py-16 md:py-0 max-w-2xl">
      <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-5">
        Yoga à Nice — Cours collectifs &amp; privés
      </p>
      <h1 class="font-sans text-4xl md:text-5xl lg:text-6xl font-bold uppercase text-[#4a5560] leading-tight mb-6">
        Le plus grand<br />studio yoga<br />
        <span class="text-[#7a9aaa]">de Nice</span>
      </h1>
      <p class="font-sans font-light text-[#7a9aaa] text-lg leading-relaxed mb-10 max-w-md">
        Un espace dédié à votre bien-être, avec des cours pour tous les niveaux et une équipe passionnée à votre service.
      </p>
      <div class="flex flex-wrap gap-4">
        <RouterLink
          to="/cours"
          class="bg-[#e8821e] text-white font-sans font-semibold text-sm tracking-widest uppercase px-8 py-4 hover:bg-[#cf7018] transition-colors"
        >
          Découvrir les cours
        </RouterLink>
        <RouterLink
          to="/contact"
          class="border border-[#4a5560] text-[#4a5560] font-sans font-semibold text-sm tracking-widest uppercase px-8 py-4 hover:bg-[#4a5560] hover:text-white transition-colors"
        >
          Nous contacter
        </RouterLink>
      </div>
    </div>

    <!-- Colonne image placeholder -->
    <div class="w-full md:w-1/2 min-h-[400px] md:min-h-0 bg-[#dce8ed] flex items-center justify-center relative overflow-hidden">
      <div class="text-center z-10">
        <div class="w-32 h-32 rounded-full bg-[#7a9aaa]/20 mx-auto mb-6 flex items-center justify-center">
          <svg class="w-16 h-16 text-[#7a9aaa]" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="32" cy="10" r="6" fill="currentColor" opacity="0.7"/>
            <path d="M32 17 L32 38" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
            <path d="M32 24 Q44 22 46 32 Q44 40 38 42" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" fill="none"/>
            <path d="M32 38 L32 56" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
            <path d="M32 20 Q20 16 16 10" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" fill="none"/>
            <path d="M32 20 Q44 16 48 10" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" fill="none"/>
          </svg>
        </div>
        <p class="font-sans text-sm font-medium text-[#7a9aaa] tracking-wide">Photo du studio</p>
        <p class="font-sans text-xs text-[#7a9aaa]/60 mt-1">1200 × 900 px recommandé</p>
      </div>
      <!-- Cercles décoratifs -->
      <div class="absolute -top-20 -right-20 w-72 h-72 rounded-full bg-[#7a9aaa]/10"></div>
      <div class="absolute -bottom-16 -left-16 w-56 h-56 rounded-full bg-[#7a9aaa]/10"></div>
    </div>
  </section>

  <!-- ═══ NAVIGATION SECONDAIRE ════════════════════════════════════════ -->
  <nav class="bg-[#b8cdd6]">
    <ul class="max-w-6xl mx-auto flex">
      <li v-for="link in secLinks" :key="link.to" class="flex-1">
        <RouterLink
          :to="link.to"
          class="block text-center font-sans text-xs font-semibold tracking-widest uppercase text-[#4a5560] py-4 hover:bg-[#7a9aaa] hover:text-white transition-colors"
          active-class="bg-[#7a9aaa] text-white"
          exact-active-class="bg-[#7a9aaa] text-white"
        >
          {{ link.label }}
        </RouterLink>
      </li>
    </ul>
  </nav>

  <!-- ═══ SECTION 2 COLONNES ════════════════════════════════════════════ -->
  <section class="py-20 px-6 bg-[#f0ede8]">
    <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-16 items-center">
      <!-- Colonne gauche -->
      <div>
        <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Programme</p>
        <h2 class="font-sans text-3xl md:text-4xl font-bold uppercase text-[#4a5560] leading-tight mb-6">
          Trouver le cours<br />qui vous convient
        </h2>
        <p class="font-sans font-light text-[#4a5560] leading-relaxed mb-4">
          Hatha, Vinyasa, Yin Yoga… Que vous soyez débutant ou pratiquant avancé, Gloria propose des cours adaptés à chaque niveau et chaque besoin.
        </p>
        <p class="font-sans font-light text-[#4a5560] leading-relaxed mb-10">
          Des petits groupes pour un accompagnement personnalisé, dans un cadre chaleureux et bienveillant.
        </p>
        <RouterLink
          to="/cours"
          class="inline-block border-2 border-[#7a9aaa] text-[#7a9aaa] font-sans font-semibold text-xs tracking-widest uppercase px-8 py-3 hover:bg-[#7a9aaa] hover:text-white transition-colors"
        >
          Trouver un cours
        </RouterLink>
      </div>

      <!-- Colonne droite -->
      <div>
        <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Galerie</p>
        <h2 class="font-sans text-3xl md:text-4xl font-bold uppercase text-[#4a5560] leading-tight mb-6">
          Nos cours<br />en images
        </h2>
        <div class="rounded-2xl overflow-hidden bg-[#dce8ed] aspect-video flex items-center justify-center">
          <div class="text-center py-12">
            <div class="w-16 h-16 rounded-full bg-[#7a9aaa]/20 mx-auto mb-4 flex items-center justify-center">
              <svg class="w-8 h-8 text-[#7a9aaa]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15.75 10.5l4.72-4.72a.75.75 0 011.28.53v11.38a.75.75 0 01-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 002.25-2.25v-9a2.25 2.25 0 00-2.25-2.25h-9A2.25 2.25 0 002.25 7.5v9a2.25 2.25 0 002.25 2.25z" />
              </svg>
            </div>
            <p class="font-sans text-sm font-medium text-[#7a9aaa]">Vidéo / Photo du cours</p>
            <p class="font-sans text-xs text-[#7a9aaa]/60 mt-1">16:9 recommandé</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══ BANDEAU CTA ════════════════════════════════════════════════════ -->
  <section class="bg-[#4a5560] py-16 px-6">
    <div class="max-w-5xl mx-auto flex flex-col md:flex-row items-center justify-between gap-8">
      <div>
        <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-3">Offre découverte</p>
        <h2 class="font-sans text-3xl md:text-4xl font-bold uppercase text-white leading-tight">
          Cours d'essai&nbsp;
          <span class="text-[#e8821e]">Gratuit&nbsp;!</span>
        </h2>
        <p class="font-sans font-light text-[#dce8ed] mt-3 max-w-md">
          Votre premier cours offert sans engagement. Venez découvrir l'ambiance du studio et rencontrer Gloria.
        </p>
      </div>
      <RouterLink
        to="/contact"
        class="shrink-0 bg-[#e8821e] text-white font-sans font-bold text-sm tracking-widest uppercase px-10 py-5 hover:bg-[#cf7018] transition-colors whitespace-nowrap"
      >
        Réserver
      </RouterLink>
    </div>
  </section>

  <!-- ═══ TÉMOIGNAGES ════════════════════════════════════════════════════ -->
  <section class="py-20 px-6 bg-[#dce8ed]">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-14">
        <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-3">Avis élèves</p>
        <h2 class="font-sans text-3xl font-bold uppercase text-[#4a5560]">Ce qu'ils disent</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-8">
        <div
          v-for="t in temoignages"
          :key="t.name"
          class="bg-white p-8 border-l-4 border-[#7a9aaa]"
        >
          <p class="font-serif text-xl font-light italic text-[#4a5560] leading-relaxed mb-6">
            "{{ t.quote }}"
          </p>
          <div>
            <p class="font-sans font-semibold text-sm text-[#4a5560]">{{ t.name }}</p>
            <p class="font-sans text-xs text-[#7a9aaa] tracking-wide mt-0.5">{{ t.role }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const secLinks = [
  { to: '/', label: 'Accueil' },
  { to: '/a-propos', label: 'À propos' },
  { to: '/cours', label: 'Cours' },
  { to: '/contact', label: 'Contact' },
]

const temoignages = [
  {
    quote: 'Gloria a transformé ma relation à mon corps. Ses cours sont une bulle de sérénité dans ma semaine chargée.',
    name: 'Sophie L.',
    role: 'Pratiquante depuis 2 ans',
  },
  {
    quote: "Une pédagogie bienveillante et précise. J'ai progressé bien plus vite que je ne l'espérais, avec une vraie écoute.",
    name: 'Marc D.',
    role: 'Débutant reconverti',
  },
]
</script>
