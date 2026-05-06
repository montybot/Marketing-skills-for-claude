# Skill — Infographie
# Déclenché par : /infographic ou étape optionnelle de /campaign

## Objectif
Produire la structure complète d'une infographie : hiérarchie de l'information, contenu de chaque bloc, données mises en forme, direction artistique — prête à envoyer à un designer ou produire dans Canva.

---

## Inputs requis
- `brand/BRAND.md` — palette, typo, ton (obligatoire)
- Sujet, données brutes, ou `campaigns/[date]/plan.md`
- Type d'infographie (voir liste ci-dessous)
- Format de diffusion : [vertical / carré / paysage]
- Données disponibles (chiffres, sources, faits clés)

---

## Types d'infographies

| Type | Usage | Structure dominante |
|------|-------|---------------------|
| **Statistique** | Données chiffrées sur un thème | Grands chiffres + contexte |
| **Processus / How-to** | Expliquer une méthode | Étapes numérotées linéaires |
| **Timeline** | Chronologie d'événements | Axe temporel + jalons |
| **Comparaison** | A vs B, avant/après | Deux colonnes parallèles |
| **Hiérarchique** | Organigramme, pyramide | Arbre ou niveaux empilés |
| **Liste illustrée** | Tips, ressources, checklist | Items + icônes + descriptions |
| **Data viz narrative** | Graphiques + storytelling | Graphiques + annotations texte |

---

## Formats et dimensions

| Format | Dimensions | Usage |
|--------|-----------|-------|
| Vertical long | 800×2000 px (min) | Pinterest, article de blog, LinkedIn |
| Carré | 1080×1080 px | Instagram Feed, Facebook |
| Paysage | 1920×1080 px | Présentation, slide, Twitter/X |
| Story | 1080×1920 px | Instagram Stories, LinkedIn Stories |

---

## Principes de hiérarchie visuelle (à appliquer impérativement)

### Règle 1 — Un message central par infographie
Avant de structurer : formuler la thèse en 1 phrase.
Exemple : "Les PME qui utilisent l'IA gagnent 30% de productivité"
Tout le contenu sert ce message. Supprimer ce qui ne le sert pas.

### Règle 2 — Hiérarchie de lecture en 3 niveaux
```
Niveau 1 — Ce qu'on voit en 3 secondes :
  → Titre principal + 1 chiffre ou visuel dominant

Niveau 2 — Ce qu'on lit en 15 secondes :
  → Sous-titres de section + données clés

Niveau 3 — Ce qu'on explore :
  → Détails, annotations, sources
```

### Règle 3 — Flux de lecture
- **Vertical** : haut → bas (lecture naturelle)
- **En Z** : haut-gauche → haut-droit → bas-gauche → bas-droit (scan rapide)
- **En F** : titre pleine largeur → colonnes → détails (articles, listes)
Indiquer dans le brief quel flux est attendu.

### Règle 4 — Palette limitée
Maximum 3-4 couleurs depuis BRAND.md :
- 1 couleur principale (données clés, titres)
- 1 couleur secondaire (éléments de support)
- 1 couleur d'accent (chiffre ou fait le plus important)
- Fond neutre (blanc, gris très clair, ou couleur BRAND.md)

### Règle 5 — Données : simplifier, sourcer, mettre en avant
- Arrondir les chiffres sauf si la précision est le message (67,3% → "~70%")
- Le chiffre le plus important = le plus grand visuellement
- Toujours citer la source (petite taille, en bas)
- 1 graphique = 1 seule donnée à comprendre

---

## Process

### 1. Définir le message central et le type
Répondre à :
- Quel est l'insight principal que le lecteur doit retenir ?
- Quel type d'infographie sert le mieux ce message ?
- Quel est le format de diffusion prévu ?

### 2. Collecter et simplifier les données
- Lister toutes les données disponibles
- Sélectionner les 3-7 données les plus parlantes (éliminer le reste)
- Identifier le chiffre "héros" (le plus fort visuellement)
- Vérifier et noter les sources

### 3. Structurer les blocs
Décomposer l'infographie en blocs logiques :

```
BLOC 0 — En-tête
  Titre principal (message central)
  Sous-titre (contexte en 1 ligne)
  Logo / marque

BLOC 1..N — Sections de contenu
  Sous-titre de section
  Donnée principale (grande taille)
  Donnée secondaire ou contexte
  Élément visuel (icône, graphique, illustration)
  Annotation si nécessaire

BLOC FINAL — Pied
  Source(s)
  CTA ou URL si applicable
  Logo
```

### 4. Rédiger le contenu de chaque bloc
Contraintes d'écriture pour les infographies :
- Titres : < 8 mots, verbe d'action ou fait direct
- Descriptions : < 20 mots par bloc (sinon c'est un article, pas une infographie)
- Données : format visuel clair (%, ×, +, →, vs)
- Pas de phrases longues — fragments intentionnels autorisés

### 5. Direction artistique
Pour chaque bloc, spécifier :
- Type de visuel (icône, illustration, graphique, photo, pictogramme)
- Style graphique : flat / line art / 3D / photo / minimaliste
- Couleur de fond du bloc
- Taille relative du texte (H1 > H2 > body > caption)
- Sens des flèches ou connecteurs si flux

### 6. Recommandation graphique par type de donnée

| Donnée | Graphique recommandé |
|--------|---------------------|
| Part / proportion | Camembert, donut, waffle chart |
| Évolution temporelle | Courbe, aire |
| Comparaison de valeurs | Barres horizontales ou verticales |
| Progression / entonnoir | Funnel, barre de progression |
| Relation entre 2 variables | Scatter plot, bubble chart |
| Géographie | Carte choroplèthe |
| Classement | Barres triées, lollipop chart |

### 7. Checklist avant livraison
- [ ] Message central formulé en 1 phrase
- [ ] Niveau 1 identifiable en < 3 secondes
- [ ] Palette ≤ 4 couleurs (depuis BRAND.md)
- [ ] Chaque bloc < 20 mots de texte
- [ ] Sources citées
- [ ] Flux de lecture indiqué
- [ ] Logo positionné (en-tête ou pied)
- [ ] Format et dimensions spécifiés

---

## Intégration Canva MCP (pour types simples)

Pour les infographies de type **liste illustrée** ou **statistique** (≤ 6 blocs, format vertical ou carré) :
→ Peut être générée via Canva MCP comme une présentation 1 slide.

Workflow :
1. Produire le brief markdown complet (ci-dessous) — **toujours en premier**
2. Si type compatible et Canva MCP disponible → `list-brand-kits` → `request-outline-review` → `generate-design-structured`
3. Exporter en PNG : `curl -L "[URL]" -o "campaigns/[date]/infographics/infographic-canva.png"`

Pour les types complexes (timeline, comparaison, data viz) → brief markdown uniquement, production par un designer.

---

## Output

`campaigns/[date]/infographics/infographic-[sujet].md` — **toujours produit en premier**
`campaigns/[date]/infographics/infographic-canva.png` — si généré via Canva MCP

Format du brief :
```markdown
# Infographie — [Titre]
Type : [statistique / processus / timeline / comparaison / liste / data viz]
Format : [vertical / carré / paysage] — [dimensions en px]
Message central : [1 phrase]
Flux de lecture : [haut→bas / Z / F]
Source des données : [référence]

---

## Palette utilisée
- Principal : #XXXXXX
- Secondaire : #XXXXXX
- Accent : #XXXXXX
- Fond : #XXXXXX

## Typographie
- Titre (H1) : [police], [taille], [graisse]
- Sous-titres (H2) : [police], [taille]
- Corps / données : [police], [taille]
- Captions / sources : [police], [taille]

---

## Structure des blocs

### BLOC 0 — En-tête
**Titre :** [texte]
**Sous-titre :** [texte]
**Visuel :** [logo, illustration d'introduction]
**Fond :** #XXXXXX

---

### BLOC 1 — [Nom de section]
**Sous-titre :** [texte]
**Donnée principale :** [chiffre ou fait clé — grande taille]
**Contexte :** [texte court]
**Visuel :** [icône / graphique / illustration — décrire précisément]
**Type de graphique :** [si applicable]
**Fond :** #XXXXXX
**Notes design :** [instructions spécifiques]

---

### [Blocs suivants...]

---

### BLOC FINAL — Pied
**Source(s) :** [référence complète]
**CTA :** [URL ou texte si applicable]
**Logo :** [position]

---

## Notes de production
- **Outil recommandé :** [Canva / Figma / Illustrator]
- **Fichiers à livrer :** [PNG 2x, PDF vectoriel, source éditable]
- **Éléments non négociables :** [logo, couleur primaire, message central]
```
