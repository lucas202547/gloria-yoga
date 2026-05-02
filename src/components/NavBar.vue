<template>
  <header class="sticky top-0 z-50 shadow-sm">
    <!-- Bandeau téléphone -->
    <div class="bg-[#7a9aaa] flex justify-end px-6 py-1.5">
      <span class="font-sans text-xs text-white tracking-wide">
        Appel Gratuit :&nbsp;<strong class="font-semibold">04-23-45-67-89</strong>
      </span>
    </div>

    <!-- Nav principale -->
    <div class="bg-[#f0ede8] border-b border-[#dce8ed]">
      <nav class="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between gap-8">

        <!-- Logo -->
        <RouterLink to="/" class="flex items-center gap-3 shrink-0">
          <svg class="w-10 h-10" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <!-- silhouette arbre (tree pose) -->
            <circle cx="20" cy="6" r="3.5" fill="#7a9aaa"/>
            <!-- tronc -->
            <rect x="19" y="10" width="2" height="12" rx="1" fill="#4a5560"/>
            <!-- jambe droite pliée -->
            <path d="M20 18 Q28 20 26 28" stroke="#4a5560" stroke-width="2" stroke-linecap="round" fill="none"/>
            <!-- jambe gauche -->
            <path d="M20 18 L20 32" stroke="#4a5560" stroke-width="2" stroke-linecap="round"/>
            <!-- bras levés -->
            <path d="M20 13 Q12 9 10 6" stroke="#7a9aaa" stroke-width="1.8" stroke-linecap="round" fill="none"/>
            <path d="M20 13 Q28 9 30 6" stroke="#7a9aaa" stroke-width="1.8" stroke-linecap="round" fill="none"/>
          </svg>
          <div class="leading-tight">
            <p class="font-serif text-xl font-semibold text-[#4a5560] tracking-wide">Gloria Yoga</p>
            <p class="font-sans text-[9px] font-medium tracking-[0.2em] uppercase text-[#7a9aaa]">Souplesse&nbsp;·&nbsp;Équilibre&nbsp;·&nbsp;Sérénité</p>
          </div>
        </RouterLink>

        <!-- Liens desktop -->
        <ul class="hidden md:flex items-center gap-6">
          <li v-for="link in links" :key="link.to">
            <RouterLink
              :to="link.to"
              class="font-sans text-xs font-medium tracking-widest uppercase text-[#4a5560] hover:text-[#7a9aaa] transition-colors px-1 py-0.5"
              active-class="text-[#7a9aaa] border-b border-[#7a9aaa]"
            >
              {{ link.label }}
            </RouterLink>
          </li>
          <li>
            <RouterLink to="/contact"
              class="bg-[#e8821e] text-white font-sans text-xs font-semibold tracking-widest uppercase px-5 py-2 hover:bg-[#cf7018] transition-colors">
              Réserver
            </RouterLink>
          </li>
        </ul>

        <!-- Bouton mobile -->
        <button
          class="md:hidden flex flex-col gap-1.5 p-2 ml-auto"
          @click="menuOpen = !menuOpen"
          aria-label="Menu"
        >
          <span class="block w-6 h-0.5 bg-[#4a5560] transition-all duration-200" :class="menuOpen ? 'rotate-45 translate-y-2' : ''"></span>
          <span class="block w-6 h-0.5 bg-[#4a5560] transition-all duration-200" :class="menuOpen ? 'opacity-0' : ''"></span>
          <span class="block w-6 h-0.5 bg-[#4a5560] transition-all duration-200" :class="menuOpen ? '-rotate-45 -translate-y-2' : ''"></span>
        </button>
      </nav>

      <!-- Menu mobile déroulant -->
      <div v-if="menuOpen" class="md:hidden border-t border-[#dce8ed] px-6 py-4 flex flex-col gap-3 bg-[#f0ede8]">
        <RouterLink
          v-for="link in links"
          :key="link.to"
          :to="link.to"
          class="font-sans text-xs font-medium tracking-widest uppercase text-[#4a5560] hover:text-[#7a9aaa] transition-colors py-1"
          active-class="text-[#7a9aaa]"
          @click="menuOpen = false"
        >
          {{ link.label }}
        </RouterLink>
        <RouterLink to="/contact"
          class="inline-block bg-[#e8821e] text-white font-sans text-xs font-semibold tracking-widest uppercase px-5 py-2 text-center mt-2 hover:bg-[#cf7018] transition-colors"
          @click="menuOpen = false">
          Réserver
        </RouterLink>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const links = [
  { to: '/', label: 'Accueil' },
  { to: '/cours', label: 'Cours' },
  { to: '/a-propos', label: 'À propos' },
  { to: '/contact', label: 'Contact' },
]
</script>
