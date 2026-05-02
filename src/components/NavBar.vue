<template>
  <header class="sticky top-0 z-50 bg-[#f4f3f0]/95 backdrop-blur-sm border-b border-[#e8e6e0]">
    <nav class="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
      <RouterLink to="/" class="font-serif text-xl font-medium tracking-wide text-[#3d4a5c] hover:text-[#c9a84c] transition-colors">
        Gloria&nbsp;<span class="text-[#c9a84c]">•</span>&nbsp;Yoga
      </RouterLink>

      <!-- Desktop nav -->
      <ul class="hidden md:flex items-center gap-8">
        <li v-for="link in links" :key="link.to">
          <RouterLink
            :to="link.to"
            class="text-sm font-sans font-medium tracking-widest uppercase text-[#3d4a5c] hover:text-[#c9a84c] transition-colors relative group"
            active-class="text-[#c9a84c]"
          >
            {{ link.label }}
            <span class="absolute -bottom-1 left-0 w-0 h-px bg-[#c9a84c] transition-all group-hover:w-full"></span>
          </RouterLink>
        </li>
      </ul>

      <!-- Mobile menu button -->
      <button
        class="md:hidden flex flex-col gap-1.5 p-2"
        @click="menuOpen = !menuOpen"
        aria-label="Menu"
      >
        <span class="block w-6 h-px bg-[#3d4a5c] transition-all" :class="menuOpen ? 'rotate-45 translate-y-2' : ''"></span>
        <span class="block w-6 h-px bg-[#3d4a5c] transition-all" :class="menuOpen ? 'opacity-0' : ''"></span>
        <span class="block w-6 h-px bg-[#3d4a5c] transition-all" :class="menuOpen ? '-rotate-45 -translate-y-2' : ''"></span>
      </button>
    </nav>

    <!-- Mobile menu -->
    <div v-if="menuOpen" class="md:hidden bg-[#f4f3f0] border-t border-[#e8e6e0] px-6 py-4 flex flex-col gap-4">
      <RouterLink
        v-for="link in links"
        :key="link.to"
        :to="link.to"
        class="text-sm font-sans font-medium tracking-widest uppercase text-[#3d4a5c] hover:text-[#c9a84c] transition-colors"
        active-class="text-[#c9a84c]"
        @click="menuOpen = false"
      >
        {{ link.label }}
      </RouterLink>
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
