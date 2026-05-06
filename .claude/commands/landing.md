# /landing — Création d'une landing page

## Déclencheur
Commande : `/landing`
Usage : `/landing` + objectif de conversion et offre, ou chemin vers plan.md

## Ce que cette commande fait

Produit le copywriting complet d'une landing page haute conversion, section par section, on-brand — avec option de génération du code HTML/CSS.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie l'objectif. Si non précisé, pose 3 questions :
   - Quel est l'objectif de conversion ? (leads / vente / inscription / démo / téléchargement)
   - Qui est l'audience cible ?
   - Quelle est l'offre principale (produit, service, lead magnet) ?
3. Demande si le code HTML est souhaité en plus du copy

### Étape 2 — Setup
Crée le dossier : `campaigns/YYYY-MM-DD_[slug]/landing/`

### Étape 3 — Rédaction du copy
Lit : `brand/BRAND.md` + `skills/landing-page.md` + plan.md (si disponible)

Produit les 9 sections dans l'ordre :
1. **Hero** — headline, subheadline, CTA, preuve rapide, visuel
2. **Problème** — douleur nommée, 3 symptômes, conséquence
3. **Solution** — positionnement, UVP
4. **Bénéfices** — 3-6 items (résultat + description)
5. **Preuve sociale** — témoignages, stats, logos
6. **Comment ça marche** — 3 étapes simples
7. **Offre / Pricing** — si applicable
8. **FAQ** — 5-7 objections levées
9. **CTA final** — récap promesse + bouton + réassurance

Checklist conversion appliquée avant livraison.

### Étape 4 — Sauvegarde
Sauvegarde : `campaigns/[date]/landing/copy.md`

### Étape 5 — Génération HTML (si demandé)
Passe le brief complet au skill `frontend-design` :
- Applique palette et typographie de `brand/BRAND.md`
- Design responsive mobile-first
- Un seul objectif de conversion, CTA visible above the fold
Sauvegarde : `campaigns/[date]/landing/index.html`

### Étape 6 — Récap
Affiche :
- Headline retenu
- UVP (proposition de valeur unique)
- Texte du CTA principal
- Liste des fichiers créés
- Notes SEO (title tag, meta description)
