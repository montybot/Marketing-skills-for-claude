# /infographic — Création d'une infographie

## Déclencheur
Commande : `/infographic`
Usage : `/infographic` + sujet, données brutes, ou chemin vers plan.md

## Ce que cette commande fait

Produit la structure complète d'une infographie : message central, hiérarchie des blocs, contenu, données simplifiées, direction artistique — brief prêt pour un designer ou Canva.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Si non précisé, pose 4 questions :
   - Quel est le sujet et le message principal à retenir ?
   - Quelles données sont disponibles ? (chiffres, faits, sources)
   - Quel type ? (statistique / processus / timeline / comparaison / liste / data viz)
   - Quel format de diffusion ? (vertical long / carré / paysage / story)

### Étape 2 — Setup
Crée le dossier : `campaigns/YYYY-MM-DD_[slug]/infographics/`

### Étape 3 — Structuration
Lit : `brand/BRAND.md` + données fournies + `skills/infographic.md`

1. **Formule le message central** en 1 phrase
2. **Sélectionne les 3-7 données clés** (élimine le reste)
3. **Identifie le chiffre "héros"** (le plus fort visuellement)
4. **Choisit le flux de lecture** (haut→bas / Z / F)
5. **Définit la palette** : 3-4 couleurs max depuis BRAND.md

### Étape 4 — Rédaction bloc par bloc
Pour chaque bloc :
- Sous-titre (< 8 mots)
- Donnée principale + contexte (< 20 mots)
- Type de visuel (icône / graphique / illustration)
- Type de graphique recommandé si donnée chiffrée
- Couleur de fond
- Notes design

Checklist hiérarchie visuelle appliquée :
- Niveau 1 identifiable en < 3 secondes
- Palette ≤ 4 couleurs
- Sources citées
- Chaque bloc < 20 mots

### Étape 5 — Brief markdown (toujours produit en premier)
Sauvegarde : `campaigns/[date]/infographics/infographic-[sujet].md`

### Étape 6 — Canva MCP (si type compatible)
Pour types simples (liste illustrée, statistique ≤ 6 blocs) :
→ `list-brand-kits` → `request-outline-review` → `generate-design-structured`
→ Export PNG : `curl -L "[URL]" -o "campaigns/[date]/infographics/infographic-canva.png"`

Pour types complexes (timeline, comparaison, data viz) → brief markdown uniquement.

### Étape 7 — Récap
Affiche :
- Message central retenu
- Type d'infographie et flux de lecture
- Nombre de blocs
- Chiffre "héros" mis en avant
- Fichiers créés
