# /carousel — Création d'un carrousel visuel

## Déclencheur
Commande : `/carousel`
Usage : `/carousel` + sujet, post source, ou chemin vers posts.md

## Ce que cette commande fait

Crée un carrousel 5-7 slides on-brand directement dans Canva via MCP, ou produit un brief markdown si Canva n'est pas disponible.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie la source : post existant, sujet libre, ou posts.md d'une campagne
3. Si sujet trop vague → demande : audience cible + message principal voulu

### Étape 2 — Setup
Si pas de dossier campagne existant :
- Crée `campaigns/YYYY-MM-DD_[slug]/carousel/`

### Étape 3 — Brief markdown (toujours en premier)
Lit : `brand/BRAND.md` + source (post/sujet) + `skills/carousel-video.md`

Génère et sauvegarde immédiatement `campaigns/[date]/carousel/carousel.md` avec les 5-7 slides :
| Slide | Rôle |
|-------|------|
| 1 | Hook fort — titre ou question qui donne envie de swiper |
| 2 | Problème — la douleur de l'audience |
| 3-5 | Valeur — 1 idée actionnable par slide |
| 6 | Résumé — récap en 3 bullets |
| 7 | CTA — action claire + handle/logo |

Ce fichier est sauvegardé **avant** tout appel Canva — c'est la source de vérité et le backup.

### Étape 4 — Création Canva MCP
Suit le workflow défini dans `skills/carousel-video.md` :

1. `list-brand-kits` → récupère le brand kit de la marque
2. `request-outline-review` → soumet l'outline avec style, audience, brand kit
   - **Attend l'approbation de l'utilisateur dans le widget**
   - Si modifications demandées → met à jour et re-soumet
3. `generate-design-structured` → génère le design après approbation
4. `get-export-formats` → vérifie les formats disponibles
5. `export-design` → exporte en PNG (réseaux sociaux) ou PDF
6. Télécharge le fichier dans le projet via Bash :
   `curl -L "[URL]" -o "campaigns/[date]/carousel/carousel-canva.png"`
7. Note le chemin local + lien Canva dans `carousel.md`

Si le téléchargement échoue → affiche le lien pour téléchargement manuel.
**Si Canva MCP non disponible :** le brief markdown (étape 3) est l'unique output.

### Étape 5 — Output
- `campaigns/[date]/carousel/carousel.md` — **toujours présent**, Canva ou non
- `campaigns/[date]/carousel/carousel-canva.png` — fichier image si généré via MCP
- `campaigns/[date]/carousel/carousel-canva.pdf` — si format PDF demandé

Prochaine étape suggérée → `/video`
