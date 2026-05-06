# /campaign — Lancement du stack complet

## Déclencheur
Commande : `/campaign`
Usage : `/campaign` puis fournis un brief (ou chemin vers brief.md)

## Ce que cette commande fait

Lance le stack marketing complet depuis un brief unique.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` existe → sinon : "Lance d'abord `/brand`"
2. Vérifie que le brief contient : objectif, audience, message clé, canaux
3. Si brief incomplet → pose les questions manquantes

### Étape 2 — Setup
1. Crée le dossier `campaigns/YYYY-MM-DD_[slug]/`
2. Sauvegarde le brief dans `campaigns/[date]/brief.md`

### Étape 3 — Orchestration parallèle

**Lance en séquence :**

```
[1] Research + Plan  →  lit : BRAND.md + brief + skills/campaign-planning.md
                         research : Perplexity MCP (perplexity_search) → fallback web search
                         produit : campaigns/[date]/plan.md

[2] Social Content   →  lit : BRAND.md + plan.md + skills/social-content.md
                         produit : campaigns/[date]/posts.md

[3] Carousel         →  lit : BRAND.md + posts.md[0] + skills/carousel-video.md
                         produit : campaigns/[date]/carousel/

[4] Video Script     →  lit : BRAND.md + plan.md + skills/carousel-video.md
                         produit : campaigns/[date]/video/script.md
```

### Étape 4 — Récap
Affiche un récap avec :
- Résumé du plan (3 bullets)
- Preview du meilleur post
- Liste des fichiers créés
- Prochaines actions suggérées
