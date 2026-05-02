<template>
  <!-- Header -->
  <section class="py-20 px-6 bg-[#3d4a5c] text-center">
    <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-4">Programme</p>
    <h1 class="font-serif text-5xl md:text-6xl font-light text-[#f4f3f0]">Les cours</h1>
  </section>

  <!-- Cours détaillés -->
  <section class="py-20 px-6 bg-[#f4f3f0]">
    <div class="max-w-4xl mx-auto flex flex-col gap-16">
      <article
        v-for="(cours, i) in cours"
        :key="cours.title"
        class="grid md:grid-cols-5 gap-10 items-start"
        :class="i % 2 === 1 ? 'md:flex-row-reverse' : ''"
      >
        <!-- Infos -->
        <div class="md:col-span-3">
          <div class="w-10 h-px bg-[#c9a84c] mb-5"></div>
          <h2 class="font-serif text-4xl font-medium text-[#3d4a5c] mb-2">{{ cours.title }}</h2>
          <p class="font-sans text-xs tracking-widest uppercase text-[#7a8a7e] mb-6">{{ cours.subtitle }}</p>
          <p class="font-sans font-light text-[#3d4a5c] leading-relaxed mb-8">{{ cours.description }}</p>
          <RouterLink to="/contact"
            class="inline-block border border-[#c9a84c] text-[#c9a84c] font-sans text-xs font-medium tracking-widest uppercase px-6 py-3 hover:bg-[#c9a84c] hover:text-white transition-colors">
            Réserver
          </RouterLink>
        </div>

        <!-- Fiche -->
        <div class="md:col-span-2 bg-white border border-[#e8e6e0] p-6 flex flex-col gap-4">
          <div v-for="info in cours.infos" :key="info.label" class="flex justify-between items-center border-b border-[#e8e6e0] pb-3 last:border-0 last:pb-0">
            <span class="font-sans text-xs tracking-widest uppercase text-[#7a8a7e]">{{ info.label }}</span>
            <span class="font-sans text-sm font-medium text-[#3d4a5c]">{{ info.value }}</span>
          </div>
        </div>
      </article>
    </div>
  </section>

  <!-- Tarifs -->
  <section class="py-20 px-6 bg-[#e8e6e0]">
    <div class="max-w-3xl mx-auto text-center">
      <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-4">Investissement</p>
      <h2 class="font-serif text-4xl font-light text-[#3d4a5c] mb-12">Tarifs</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div v-for="t in tarifs" :key="t.label" class="bg-[#f4f3f0] p-8 border border-[#e8e6e0] hover:border-[#c9a84c] transition-colors">
          <p class="font-serif text-4xl text-[#c9a84c] mb-2">{{ t.price }}</p>
          <p class="font-sans text-sm font-semibold text-[#3d4a5c] mb-2">{{ t.label }}</p>
          <p class="font-sans text-xs font-light text-[#7a8a7e]">{{ t.detail }}</p>
        </div>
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
