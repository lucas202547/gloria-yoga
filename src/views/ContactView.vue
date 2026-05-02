<template>
  <div>
  <!-- Header -->
  <section class="py-20 px-6 bg-[#4a5560] text-center">
    <p class="font-sans text-xs font-medium tracking-[0.3em] uppercase text-[#7a9aaa] mb-4">Parlons-nous</p>
    <h1 class="font-sans text-5xl md:text-6xl font-bold uppercase text-white">Contact</h1>
  </section>

  <!-- Formulaire -->
  <section class="py-24 px-6 bg-[#f0ede8]">
    <div class="max-w-2xl mx-auto">
      <!-- Succès -->
      <div v-if="success" class="bg-[#dce8ed] border border-[#7a9aaa] p-8 text-center mb-8">
        <p class="font-sans text-2xl font-bold uppercase text-[#4a5560] mb-2">Message envoyé ✦</p>
        <p class="font-sans font-light text-[#7a9aaa]">Merci ! Gloria vous répondra dans les plus brefs délais.</p>
        <button @click="reset" class="mt-6 font-sans text-xs tracking-widest uppercase text-[#e8821e] hover:text-[#4a5560] transition-colors border-b border-[#e8821e]">
          Envoyer un autre message
        </button>
      </div>

      <form v-else @submit.prevent="submitForm" novalidate>
        <div class="w-10 h-1 bg-[#7a9aaa] mb-10"></div>
        <p class="font-sans font-light text-[#7a9aaa] mb-10 leading-relaxed">
          Une question sur les cours, une envie de prendre un premier rendez-vous ? Écrivez-moi, je vous réponds sous 48h.
        </p>

        <!-- Erreur globale -->
        <div v-if="errorMsg" class="bg-red-50 border border-red-300 text-red-700 font-sans text-sm p-4 mb-8">
          {{ errorMsg }}
        </div>

        <div class="flex flex-col gap-6">
          <!-- Nom -->
          <div>
            <label class="block font-sans text-xs font-semibold tracking-widest uppercase text-[#4a5560] mb-2" for="nom">Nom complet *</label>
            <input
              id="nom"
              v-model="form.nom"
              type="text"
              required
              placeholder="Votre nom"
              class="w-full bg-white border border-[#dce8ed] focus:border-[#7a9aaa] outline-none px-4 py-3 font-sans text-sm text-[#4a5560] placeholder-[#7a9aaa]/50 transition-colors"
            />
          </div>

          <!-- Email -->
          <div>
            <label class="block font-sans text-xs font-semibold tracking-widest uppercase text-[#4a5560] mb-2" for="email">Adresse email *</label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              required
              placeholder="votre@email.com"
              class="w-full bg-white border border-[#dce8ed] focus:border-[#7a9aaa] outline-none px-4 py-3 font-sans text-sm text-[#4a5560] placeholder-[#7a9aaa]/50 transition-colors"
            />
          </div>

          <!-- Cours -->
          <div>
            <label class="block font-sans text-xs font-semibold tracking-widest uppercase text-[#4a5560] mb-2" for="cours">Cours souhaité</label>
            <select
              id="cours"
              v-model="form.cours"
              class="w-full bg-white border border-[#dce8ed] focus:border-[#7a9aaa] outline-none px-4 py-3 font-sans text-sm text-[#4a5560] transition-colors appearance-none cursor-pointer"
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
            <label class="block font-sans text-xs font-semibold tracking-widest uppercase text-[#4a5560] mb-2" for="message">Message *</label>
            <textarea
              id="message"
              v-model="form.message"
              required
              rows="5"
              placeholder="Dites-moi en quelques mots ce qui vous amène…"
              class="w-full bg-white border border-[#dce8ed] focus:border-[#7a9aaa] outline-none px-4 py-3 font-sans text-sm text-[#4a5560] placeholder-[#7a9aaa]/50 transition-colors resize-none"
            ></textarea>
          </div>

          <!-- Submit -->
          <button
            type="submit"
            :disabled="loading"
            class="w-full bg-[#e8821e] text-white font-sans font-bold text-sm tracking-widest uppercase py-4 hover:bg-[#cf7018] transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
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
  <section class="py-16 px-6 bg-[#dce8ed]">
    <div class="max-w-3xl mx-auto grid md:grid-cols-3 gap-8 text-center">
      <div v-for="info in infos" :key="info.label">
        <p class="font-sans text-xs font-semibold tracking-widest uppercase text-[#7a9aaa] mb-2">{{ info.label }}</p>
        <p class="font-sans font-medium text-[#4a5560]">{{ info.value }}</p>
      </div>
    </div>
  </section>
  </div>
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
  { label: 'Email', value: 'gloria@yoga-nice.fr' },
  { label: 'Studio', value: 'Nice — Cours Saleya' },
  { label: 'Réponse', value: 'Sous 48 heures' },
]
</script>
