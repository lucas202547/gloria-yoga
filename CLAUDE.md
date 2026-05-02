# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # serveur de développement Vite (http://localhost:5173)
npm run build     # build de production dans /dist
npm run preview   # prévisualiser le build de production
```

Pas de linter ni de tests configurés pour l'instant.

## Environment

Copier `.env.example` en `.env` et renseigner :

```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

Le client Supabase est instancié une seule fois dans `src/lib/supabase.js` et doit être importé depuis là dans toutes les vues ou composants qui en ont besoin.

## Architecture

Application Vue 3 (Composition API, `<script setup>`) + Vite + Tailwind CSS v4 + Vue Router 4.

**Routing** (`src/router/index.js`) : 4 routes, toutes en lazy-load sauf Home. `scrollBehavior` ramène systématiquement en haut de page à chaque navigation.

**Layout** (`src/App.vue`) : enveloppe `NavBar` / `<RouterView>` / `Footer` dans une colonne `min-h-screen flex flex-col`. Les vues s'empilent dans `<main class="flex-1">`.

**Palette & typographie** (`src/style.css`) : les couleurs et fontes sont définies comme custom properties Tailwind via `@theme`. Utiliser les tokens CSS (`bg-beige`, `text-accent`, etc.) plutôt que les valeurs hexadécimales en dur.

| Token | Valeur | Usage |
|---|---|---|
| `beige` | `#f0ede8` | fond principal |
| `bleu-pale` | `#dce8ed` | fond sections alternées |
| `accent` | `#7a9aaa` | couleur de marque / liens actifs |
| `texte` | `#4a5560` | texte principal |
| `orange` | `#e8821e` | CTA / boutons primaires |
| `nav-pale` | `#b8cdd6` | bandeau navigation secondaire |
| `serif` | Cormorant Garamond | titres décoratifs, citations |
| `sans` | Jost | tout le reste |

**Données** : les contenus (cours, tarifs, témoignages, liens de navigation) sont définis directement dans les `<script setup>` des vues sous forme de tableaux JS — pas de store global ni d'appel API pour l'instant. Quand une vue aura besoin de Supabase, importer `{ supabase }` depuis `src/lib/supabase.js`.

**Composants partagés** : `NavBar` gère le menu burger mobile via un `ref` local `menuOpen`. `Footer` calcule `year` à la volée. Les deux listes de liens sont dupliquées dans chaque composant (pas de source unique).
