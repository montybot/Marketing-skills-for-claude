# /ad — Brief créatif publicitaire

## Déclencheur
Commande : `/ad`
Usage : `/ad` + plateforme, objectif et offre, ou chemin vers plan.md

## Ce que cette commande fait

Produit des briefs créatifs visuels complets pour Meta Ads et/ou Google Display — copy avec comptage de caractères, direction artistique, specs techniques, variantes A/B.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Si non précisé, pose 4 questions :
   - Quelle plateforme ? (Meta / Google Display / les deux)
   - Quel objectif ? (awareness / trafic / leads / conversion / retargeting)
   - Quel format ? (Feed / Stories / Reels / Carrousel / RDA)
   - Quelle offre ou message principal ?

### Étape 2 — Setup
Crée le dossier : `campaigns/YYYY-MM-DD_[slug]/ads/`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + `skills/ad-creatives.md` + plan.md (si disponible)

**Pour Meta :**
Produit par format demandé, avec 2 variantes A/B minimum :
- Concept créatif (angle + promesse visuelle)
- Direction artistique (visuel, ambiance, texte à l'écran)
- Copy complet : primary text (125 car.), headline (27 car.), description (27 car.), CTA bouton
- Specs techniques : dimensions, poids, durée si vidéo
- Notes de production pour le designer

**Pour Google Display (RDA) :**
Produit le jeu complet d'éléments :
- 5 short headlines (15 car. max chacun)
- 1 long headline (90 car. max)
- 5 descriptions (90 car. max chacune)
- Business name (25 car. max)
- Description des images requises (paysage 1,91:1 + carré 1:1 + logos)

Tous les comptages de caractères sont précis et affichés.
Checklist technique vérifiée avant livraison.

### Étape 4 — Output
Sauvegarde :
- `campaigns/[date]/ads/brief-meta.md` — si Meta
- `campaigns/[date]/ads/brief-google-display.md` — si Google Display

Affiche :
- Angle créatif retenu et pourquoi
- Copy headline de chaque variante
- Récap des formats produits
- KPI suggéré pour mesurer chaque variante A/B
