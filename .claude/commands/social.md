# /social — Génération de posts réseaux sociaux

## Déclencheur
Commande : `/social`
Usage : `/social` + brief, sujet, ou chemin vers plan.md existant

## Ce que cette commande fait

Produit 5 posts réseaux sociaux on-brand avec 2 versions chacun (LinkedIn + Instagram/Twitter).

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie le contexte : brief direct, sujet libre, ou plan existant
3. Si sujet trop vague → pose 2-3 questions ciblées (audience, objectif, canal principal)

### Étape 2 — Setup
Si pas de dossier campagne existant :
- Crée `campaigns/YYYY-MM-DD_[slug]/`
- Sauvegarde le brief/sujet dans `campaigns/[date]/brief.md`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + `brand/references/` (si disponible) + `skills/social-content.md`

Produit 5 posts avec angles variés :
1. Hook data/stat
2. Storytelling
3. Liste de valeur
4. Contre-intuition
5. Social proof / résultat

Chaque post en 2 versions :
- LinkedIn : 1200-1800 caractères
- Instagram/Twitter : 150-300 caractères + 3-5 hashtags

### Étape 4 — Output + Récap
Sauvegarde : `campaigns/[date]/posts.md`

Affiche :
- Les 5 posts complets
- Quel post est le plus fort pour un carrousel → `/carousel`
