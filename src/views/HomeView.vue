<template>
  <!-- Hero -->
  <section class="relative min-h-[90vh] flex items-center justify-center bg-[#3d4a5c] overflow-hidden">
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-1/4 left-1/4 w-96 h-96 rounded-full bg-[#c9a84c] blur-3xl"></div>
      <div class="absolute bottom-1/4 right-1/4 w-72 h-72 rounded-full bg-[#7a8a7e] blur-3xl"></div>
    </div>
    <div class="relative text-center px-6 max-w-3xl mx-auto">
      <p class="text-[#c9a84c] font-sans text-sm tracking-[0.3em] uppercase mb-6">Yoga &amp; Bien-être à Paris</p>
      <h1 class="font-serif text-5xl md:text-7xl font-light text-[#f4f3f0] leading-tight mb-8">
        Retrouvez l'équilibre<br /><em class="text-[#c9a84c]">en vous</em>
      </h1>
      <p class="font-sans font-light text-[#e8e6e0] text-lg md:text-xl leading-relaxed mb-12 max-w-xl mx-auto">
        Un espace pour ralentir, respirer et revenir à l'essentiel. Gloria vous guide vers une pratique authentique et bienveillante.
      </p>
      <RouterLink
        to="/cours"
        class="inline-block bg-[#c9a84c] text-[#3d4a5c] font-sans font-semibold text-sm tracking-widest uppercase px-10 py-4 hover:bg-[#f4f3f0] transition-colors"
      >
        Découvrir les cours
      </RouterLink>
    </div>
  </section>

  <!-- Cours -->
  <section class="py-24 px-6 bg-[#f4f3f0]">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-16">
        <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-3">Pratique</p>
        <h2 class="font-serif text-4xl md:text-5xl font-light text-[#3d4a5c]">Les cours proposés</h2>
      </div>
      <div class="grid md:grid-cols-3 gap-8">
        <div
          v-for="cours in coursCards"
          :key="cours.title"
          class="group bg-white border border-[#e8e6e0] p-8 hover:border-[#c9a84c] transition-colors"
        >
          <div class="w-12 h-px bg-[#c9a84c] mb-6"></div>
          <h3 class="font-serif text-2xl font-medium text-[#3d4a5c] mb-3">{{ cours.title }}</h3>
          <p class="font-sans text-sm font-light text-[#7a8a7e] leading-relaxed mb-6">{{ cours.description }}</p>
          <span class="inline-block text-xs font-sans font-medium tracking-widest uppercase text-[#c9a84c] border border-[#c9a84c] px-3 py-1">
            {{ cours.level }}
          </span>
        </div>
      </div>
      <div class="text-center mt-12">
        <RouterLink to="/cours" class="font-sans text-sm tracking-widest uppercase text-[#3d4a5c] hover:text-[#c9a84c] transition-colors border-b border-[#3d4a5c] hover:border-[#c9a84c] pb-1">
          Voir tous les cours
        </RouterLink>
      </div>
    </div>
  </section>

  <!-- Témoignages -->
  <section class="py-24 px-6 bg-[#e8e6e0]">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-16">
        <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-3">Témoignages</p>
        <h2 class="font-serif text-4xl md:text-5xl font-light text-[#3d4a5c]">Ce qu'ils disent</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-8">
        <div
          v-for="t in temoignages"
          :key="t.name"
          class="bg-[#f4f3f0] p-8 border-l-2 border-[#c9a84c]"
        >
          <p class="font-serif text-xl font-light italic text-[#3d4a5c] leading-relaxed mb-6">
            "{{ t.quote }}"
          </p>
          <div>
            <p class="font-sans font-semibold text-sm text-[#3d4a5c]">{{ t.name }}</p>
            <p class="font-sans text-xs text-[#7a8a7e] tracking-wide">{{ t.role }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA final -->
  <section class="py-20 px-6 bg-[#f4f3f0] text-center">
    <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-4">Commencez votre voyage</p>
    <h2 class="font-serif text-3xl md:text-4xl font-light text-[#3d4a5c] mb-8">Prêt(e) à vous rejoindre ?</h2>
    <RouterLink
      to="/contact"
      class="inline-block border border-[#3d4a5c] text-[#3d4a5c] font-sans font-medium text-sm tracking-widest uppercase px-10 py-4 hover:bg-[#3d4a5c] hover:text-[#f4f3f0] transition-colors"
    >
      Me contacter
    </RouterLink>
  </section>
</template>

<script setup>
const coursCards = [
  {
    title: 'Hatha Yoga',
    description: 'Un yoga doux et structuré qui associe postures, respiration et méditation. Idéal pour ancrer une pratique régulière.',
    level: 'Tous niveaux',
  },
  {
    title: 'Vinyasa Flow',
    description: 'Une pratique dynamique où le souffle guide le mouvement. Chaque séance est unique, créative et énergisante.',
    level: 'Intermédiaire',
  },
  {
    title: 'Yin Yoga',
    description: 'Des postures tenues en silence pour libérer les tensions profondes. Une invitation à la lâcher-prise total.',
    level: 'Tous niveaux',
  },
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
