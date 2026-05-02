<template>
  <!-- Header -->
  <section class="py-20 px-6 bg-[#4a5560] text-center">
    <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Programme</p>
    <h1 class="font-sans text-5xl md:text-6xl font-bold uppercase text-white">Les cours</h1>
  </section>

  <!-- Cours détaillés -->
  <section class="py-20 px-6 bg-[#f0ede8]">
    <div class="max-w-4xl mx-auto flex flex-col gap-16">
      <article
        v-for="(cours, i) in cours"
        :key="cours.title"
        class="grid md:grid-cols-5 gap-10 items-start"
      >
        <!-- Infos -->
        <div class="md:col-span-3">
          <div class="w-10 h-1 bg-[#7a9aaa] mb-5"></div>
          <h2 class="font-sans text-3xl font-bold uppercase text-[#4a5560] mb-2">{{ cours.title }}</h2>
          <p class="font-sans text-xs tracking-widest uppercase text-[#7a9aaa] mb-6">{{ cours.subtitle }}</p>
          <p class="font-sans font-light text-[#4a5560] leading-relaxed mb-8">{{ cours.description }}</p>
          <RouterLink to="/contact"
            class="inline-block bg-[#e8821e] text-white font-sans text-xs font-semibold tracking-widest uppercase px-6 py-3 hover:bg-[#cf7018] transition-colors">
            Réserver ce cours
          </RouterLink>
        </div>

        <!-- Fiche -->
        <div class="md:col-span-2 bg-[#dce8ed] border border-[#b8cdd6] p-6 flex flex-col gap-4">
          <div v-for="info in cours.infos" :key="info.label" class="flex justify-between items-center border-b border-[#b8cdd6] pb-3 last:border-0 last:pb-0">
            <span class="font-sans text-xs tracking-widest uppercase text-[#7a9aaa]">{{ info.label }}</span>
            <span class="font-sans text-sm font-semibold text-[#4a5560]">{{ info.value }}</span>
          </div>
        </div>
      </article>
    </div>
  </section>

  <!-- Tarifs -->
  <section class="py-20 px-6 bg-[#dce8ed]">
    <div class="max-w-3xl mx-auto text-center">
      <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Investissement</p>
      <h2 class="font-sans text-4xl font-bold uppercase text-[#4a5560] mb-12">Tarifs</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div v-for="t in tarifs" :key="t.label" class="bg-white border border-[#b8cdd6] p-8 hover:border-[#7a9aaa] transition-colors">
          <p class="font-serif text-5xl text-[#e8821e] font-light mb-3">{{ t.price }}</p>
          <p class="font-sans text-sm font-semibold text-[#4a5560] mb-2">{{ t.label }}</p>
          <p class="font-sans text-xs font-light text-[#7a9aaa]">{{ t.detail }}</p>
        </div>
      </div>
      <div class="mt-10">
        <RouterLink to="/contact"
          class="inline-block bg-[#e8821e] text-white font-sans font-semibold text-sm tracking-widest uppercase px-10 py-4 hover:bg-[#cf7018] transition-colors">
          Réserver un cours d'essai gratuit
        </RouterLink>
      </div>
    </div>
  </section>
</template>

<script setup>
const cours = [
  {
    title: 'Hatha Yoga',
    subtitle: 'Ancrage & équilibre',
    description: 'Le Hatha Yoga est la forme classique du yoga. À travers des postures (asanas) tenues avec conscience et une attention portée à la respiration (pranayama), vous développez force, souplesse et sérénité. Chaque cours commence par une phase de centrage et se termine par une relaxation guidée (savasana).',
    infos: [
      { label: 'Horaires', value: 'Mar. & Jeu. 18h30' },
      { label: 'Durée', value: '75 minutes' },
      { label: 'Niveau', value: 'Tous niveaux' },
      { label: 'Places', value: '10 max.' },
    ],
  },
  {
    title: 'Vinyasa Flow',
    subtitle: 'Mouvement & souffle',
    description: 'Le Vinyasa est un yoga en mouvement où chaque posture s\'enchaîne sur le rythme du souffle. La pratique est créative, musicale et toujours renouvelée. Elle développe la force musculaire, la coordination et une véritable connexion corps-esprit. Une séance tonique et méditative à la fois.',
    infos: [
      { label: 'Horaires', value: 'Mer. 7h30 / Sam. 10h' },
      { label: 'Durée', value: '60 minutes' },
      { label: 'Niveau', value: 'Intermédiaire' },
      { label: 'Places', value: '12 max.' },
    ],
  },
  {
    title: 'Yin Yoga',
    subtitle: 'Lâcher-prise & profondeur',
    description: 'Le Yin Yoga invite à maintenir des postures au sol pendant 3 à 5 minutes, en laissant la pesanteur faire son œuvre. Il cible les tissus profonds — fascias, ligaments, articulations — et libère des tensions chroniques. Un retour bienvenu au calme et à l\'introspection.',
    infos: [
      { label: 'Horaires', value: 'Lun. 19h30 / Dim. 9h' },
      { label: 'Durée', value: '75 minutes' },
      { label: 'Niveau', value: 'Tous niveaux' },
      { label: 'Places', value: '8 max.' },
    ],
  },
]

const tarifs = [
  { price: '18€', label: 'Cours à l\'unité', detail: 'Sans engagement' },
  { price: '75€', label: 'Carnet 5 cours', detail: 'Valable 3 mois' },
  { price: '130€', label: 'Carnet 10 cours', detail: 'Valable 6 mois' },
]
</script>
