# /podcast — Script podcast complet

## Déclencheur
Commande : `/podcast`
Usage : `/podcast` + sujet, invité et durée, ou chemin vers plan.md

## Ce que cette commande fait

Produit la structure complète d'un épisode : arc narratif, questions ouvertes par bloc, talking points, intro et outro scriptés, show notes — adapté au format et à la durée cible.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Si non précisé, pose 4 questions :
   - Quel format ? (interview / solo / table ronde / narration)
   - Quel sujet / thème principal ?
   - Quelle durée cible ? (15-20 min / 30-45 min / 60-90 min)
   - Invité(s) ? (nom + rôle + expertise si interview)

### Étape 2 — Setup
Crée le dossier : `campaigns/YYYY-MM-DD_[slug]/podcast/`

### Étape 3 — Arc narratif
Avant les questions, formule :
- La **promesse** de l'épisode (ce que l'auditeur repart avec)
- L'**arc** : point A → point B (transformation)
- Le **moment fort** : l'insight central

### Étape 4 — Structure par blocs
Lit : `brand/BRAND.md` + `skills/podcast-script.md`

Découpe en blocs selon la durée :
- 15-20 min → 2 blocs + 6-8 questions
- 30-45 min → 3 blocs + 12-15 questions
- 60-90 min → 4-5 blocs + 20-25 questions

Pour chaque bloc :
- Talking points (3-5 points clés à couvrir)
- Exemples et stats à mentionner
- Questions ouvertes (ouverture / approfondissement / relance / transition)

### Étape 5 — Intro et outro scriptés
**Intro :** hook + teaser + présentation hôte + présentation invité + transition
**Outro :** résumé 3 points + remerciements + 1 seul CTA + teaser prochain épisode

### Étape 6 — Show notes
- Titre SEO (60-80 caractères)
- Description 150 mots pour Spotify/Apple Podcasts
- Chapitrage avec timestamps
- Bio invité
- Liens mentionnés
- 5-8 hashtags

### Étape 7 — Output
Sauvegarde :
- `campaigns/[date]/podcast/script-[episode].md` — script complet
- `campaigns/[date]/podcast/shownotes-[episode].md` — show notes prêtes à publier

Affiche :
- Arc narratif (point A → B)
- Nombre de blocs et questions
- Hook de l'intro
- CTA retenu pour l'outro
