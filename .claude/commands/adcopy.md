# /adcopy — Variantes de textes publicitaires

## Déclencheur
Commande : `/adcopy`
Usage : `/adcopy` + plateforme, offre et mots-clés, ou chemin vers plan.md

## Ce que cette commande fait

Produit toutes les variantes de textes pub pour Google Ads (RSA + extensions) et/ou Meta Ads (5 variantes par élément) — caractères comptés précisément, angles variés, matrice A/B documentée.

> Textes uniquement. Pour le brief visuel (direction artistique) → `/ad`

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Si non précisé, pose 4 questions :
   - Quelle plateforme ? (Google Ads / Meta Ads / les deux)
   - Quelle offre / message principal ?
   - Quels mots-clés cibles ? (Google uniquement)
   - Quel objectif ? (trafic / leads / conversion)

### Étape 2 — Setup
Crée ou réutilise : `campaigns/YYYY-MM-DD_[slug]/ads/`

### Étape 3 — Google Ads (si demandé)
Lit : `brand/BRAND.md` + `skills/ad-copy.md`

Produit pour les RSA :
- **15 headlines** (30 car. max) répartis sur 7 angles : bénéfice / USP / CTA / social proof / urgence / marque / mot-clé
- **Stratégie de pinning** : quels headlines épingler en position 1 et 2
- **Variantes DKI** si mots-clés fournis (avec fallback)
- **4 descriptions** (90 car. max) — bénéfice / social proof / objection / urgence
- **2 paths** (15 car. max chacun)

Extensions :
- **Sitelinks** : 4-8 liens avec titre (25 car.) + 2 descriptions (35 car.)
- **Callouts** : 6-10 accroches (25 car. max)
- **Structured Snippets** : type + 4-8 valeurs (25 car. max)

### Étape 4 — Meta Ads (si demandé)
Produit 5 variantes de chaque élément :
- **Primary texts** (125 car. recommandés) — 1 angle par variante : bénéfice / douleur / social proof / curiosité / urgence
- **Headlines** (27 car. recommandés) — chiffre / question / affirmation / impératif / bénéfice émotionnel
- **Descriptions** (27 car. recommandés) — garantie / social proof / objection / urgence / fonctionnalité

Règles appliquées : pas de "vous/votre", pas de majuscules excessives, ton BRAND.md.

### Étape 5 — Matrice A/B
Documente pour chaque test : variable testée / variante A / variante B / KPI à mesurer.
1 seule variable changée par test.

### Étape 6 — Output
Sauvegarde :
- `campaigns/[date]/ads/copy-google.md` — si Google Ads
- `campaigns/[date]/ads/copy-meta.md` — si Meta Ads

Affiche :
- Récap des angles couverts
- Headlines les plus forts (recommandation position 1 et 2)
- Primary text recommandé pour commencer
- 3 tests A/B prioritaires suggérés
