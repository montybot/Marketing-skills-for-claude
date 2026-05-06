# /plan — Plan stratégique + slide deck

## Déclencheur
Commande : `/plan`
Usage : `/plan` puis fournis un brief (ou chemin vers brief.md)

## Ce que cette commande fait

Produit un plan de campagne stratégique complet + slide deck à partir d'un brief.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Vérifie que le brief contient : objectif, audience, message clé, canaux
3. Si brief incomplet → pose les questions manquantes avant de continuer

### Étape 2 — Setup
1. Crée le dossier `campaigns/YYYY-MM-DD_[slug]/`
2. Sauvegarde le brief dans `campaigns/[date]/brief.md`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + brief + `skills/campaign-planning.md`

Research marché : utilise **Perplexity MCP** (`perplexity_search`) si disponible, sinon web search natif. Effectue 3-4 requêtes ciblées sur le secteur, les angles qui performent, et les concurrents.

Produit :
- `campaigns/[date]/plan.md` — plan stratégique complet (persona, funnel, messages, roadmap, KPIs)
- `campaigns/[date]/deck.md` — contenu des 9 slides

### Étape 4 — Récap
Affiche :
- 3 insights marché clés retenus
- Message central de la campagne
- Nombre de contenus prévus
- Prochaine étape suggérée → `/social`
