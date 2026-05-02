<template>
  <!-- Header -->
  <section class="py-20 px-6 bg-[#3d4a5c] text-center">
    <p class="text-[#c9a84c] font-sans text-xs tracking-[0.3em] uppercase mb-4">Parlons-nous</p>
    <h1 class="font-serif text-5xl md:text-6xl font-light text-[#f4f3f0]">Contact</h1>
  </section>

  <!-- Formulaire -->
  <section class="py-24 px-6 bg-[#f4f3f0]">
    <div class="max-w-2xl mx-auto">
      <!-- Succès -->
      <div v-if="success" class="bg-[#7a8a7e]/10 border border-[#7a8a7e] p-8 text-center mb-8">
        <p class="font-serif text-2xl text-[#3d4a5c] mb-2">Message envoyé ✦</p>
        <p class="font-sans font-light text-[#7a8a7e]">Merci ! Gloria vous répondra dans les plus brefs délais.</p>
        <button @click="reset" class="mt-6 font-sans text-xs tracking-widest uppercase text-[#c9a84c] hover:text-[#3d4a5c] transition-colors border-b border-[#c9a84c]">
          Envoyer un autre message
        </button>
      </div>

      <form v-else @submit.prevent="submitForm" novalidate>
        <div class="w-10 h-px bg-[#c9a84c] mb-10"></div>
        <p class="font-sans font-light text-[#7a8a7e] mb-10 leading-relaxed">
          Une question sur les cours, une envie de prendre un premier rendez-vous ? Écrivez-moi, je vous réponds sous 48h.
        </p>

        <!-- Erreur globale -->
        <div v-if="errorMsg" class="bg-red-50 border border-red-200 text-red-700 font-sans text-sm p-4 mb-8">
          {{ errorMsg }}
        </div>

        <div class="flex flex-col gap-6">
          <!-- Nom -->
          <div>
            <label class="block font-sans text-xs tracking-widest uppercase text-[#7a8a7e] mb-2" for="nom">Nom complet *</label>
            <input
              id="nom"
              v-model="form.nom"
              type="text"
              required
              placeholder="Votre nom"
              class="w-full bg-white border border-[#e8e6e0] focus:border-[#c9a84c] outline-none px-4 py-3 font-sans text-sm text-[#3d4a5c] placeholder-[#7a8a7e]/50 transition-colors"
            />
          </div>

          <!-- Email -->
          <div>
            <label class="block font-sans text-xs tracking-widest uppercase text-[#7a8a7e] mb-2" for="email">Adresse email *</label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              required
              placeholder="votre@email.com"
              class="w-full bg-white border border-[#e8e6e0] focus:border-[#c9a84c] outline-none px-4 py-3 font-sans text-sm text-[#3d4a5c] placeholder-[#7a8a7e]/50 transition-colors"
            />
          </div>

          <!-- Cours -->
          <div>
            <label class="block font-sans text-xs tracking-widest uppercase text-[#7a8a7e] mb-2" for="cours">Cours souhaité</label>
            <select
              id="cours"
              v-model="form.cours"
              class="w-full bg-white border border-[#e8e6e0] focus:border-[#c9a84c] outline-none px-4 py-3 font-sans text-sm text-[#3d4a5c] transition-colors appearance-none cursor-pointer"
            >
              <option value="">Choisir un cours…</option>
              <option value="hatha">Hatha Yoga</option>
              <option value="vinyasa">Vinyasa Flow</option>
              <option value="yin">Yin Yoga</option>
              <option value="cours-prive">Cours privé</option>
            </select>
          </div>

          <!-- Message -->
          <div>
            <label class="block font-sans text-xs tracking-widest uppercase text-[#7a8a7e] mb-2" for="message">Message *</label>
            <textarea
              id="message"
              v-model="form.message"
              required
              rows="5"
              placeholder="Dites-moi en quelques mots ce qui vous amène…"
              class="w-full bg-white border border-[#e8e6e0] focus:border-[#c9a84c] outline-none px-4 py-3 font-sans text-sm text-[#3d4a5c] placeholder-[#7a8a7e]/50 transition-colors resize-none"
            ></textarea>
          </div>

          <!-- Submit -->
          <button
            type="submit"
            :disabled="loading"
            class="w-full bg-[#3d4a5c] text-[#f4f3f0] font-sans font-medium text-sm tracking-widest uppercase py-4 hover:bg-[#c9a84c] transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
          >
            <span v-if="loading" class="flex items-center justify-center gap-3">
              <svg class="animate-spin w-4 h-4" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
              </svg>
              Envoi en cours…
            </span>
            <span v-else>Envoyer le message</span>
          </button>
        </div>
      </form>
    </div>
  </section>

  <!-- Infos pratiques -->
  <section class="py-16 px-6 bg-[#e8e6e0]">
    <div class="max-w-3xl mx-auto grid md:grid-cols-3 gap-8 text-center">
      <div v-for="info in infos" :key="info.label">
        <p class="font-sans text-xs tracking-widest uppercase text-[#c9a84c] mb-2">{{ info.label }}</p>
        <p class="font-sans font-light text-[#3d4a5c]">{{ info.value }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { supabase } from '../lib/supabase.js'

const loading = ref(false)
const success = ref(false)
const errorMsg = ref('')

const form = reactive({
  nom: '',
  email: '',
  cours: '',
  message: '',
})

async function submitForm() {
  if (!form.nom || !form.email || !form.message) {
    errorMsg.value = 'Merci de remplir tous les champs obligatoires.'
    return
  }
  errorMsg.value = ''
  loading.value = true

  const { error } = await supabase.from('contacts').insert([
    {
      nom: form.nom,
      email: form.email,
      cours: form.cours || null,
      message: form.message,
    },
  ])

  loading.value = false

  if (error) {
    errorMsg.value = 'Une erreur est survenue. Veuillez réessayer ou me contacter directement par email.'
  } else {
    success.value = true
  }
}

function reset() {
  success.value = false
  form.nom = ''
  form.email = ''
  form.cours = ''
  form.message = ''
}

const infos = [
  { label: 'Email', value: 'gloria@yoga-paris.fr' },
  { label: 'Studio', value: 'Paris 11e — Bastille' },
  { label: 'Réponse', value: 'Sous 48 heures' },
]
</script>
