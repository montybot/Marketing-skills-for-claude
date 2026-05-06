# /video — Script vidéo + storyboard

## Déclencheur
Commande : `/video`
Usage : `/video` + sujet, post source, ou chemin vers plan.md

## Ce que cette commande fait

Produit un script vidéo court (30-90 sec) + storyboard textuel, adapté à LinkedIn, Instagram Reels ou TikTok.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie la source : plan existant, post, ou sujet libre
3. Si format non précisé → demande : durée cible (30s / 60s / 90s) + canal principal

### Étape 2 — Setup
Si pas de dossier campagne existant :
- Crée `campaigns/YYYY-MM-DD_[slug]/video/`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + source + section vidéo de `skills/carousel-video.md`

Format court (30 sec) :
- [0-3s] Hook visuel ou phrase d'accroche
- [3-10s] Problème ou contexte
- [10-25s] Solution / valeur / démonstration
- [25-30s] CTA

Format moyen (60-90 sec) :
- [0-5s] Hook fort
- [5-20s] Problème développé
- [20-50s] 3 points de valeur (10s chacun)
- [50-80s] Preuve / résultat
- [80-90s] CTA

Output du script en tableau : Timecode | Voix | Visuel | Texte à l'écran

### Étape 4 — Output
Sauvegarde :
- `campaigns/[date]/video/script.md` — script complet
- `campaigns/[date]/video/storyboard.md` — description visuelle scène par scène

Notes de production incluses : musique suggérée, rythme, captions, CTA exact.
