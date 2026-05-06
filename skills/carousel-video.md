# Skill — Carousel Design
# Déclenché par : /carousel ou étape 3 de /campaign

## Objectif
Produire un carrousel 5-7 slides structuré et on-brand — avec création directe dans Canva via MCP si disponible, sinon brief markdown pour designer.

---

## Inputs requis
- `brand/BRAND.md` — palette, typo, ton
- Un post ou sujet source
- `campaigns/[date]/posts.md` (si /campaign)

---

## Structure type d'un carrousel

| Slide | Rôle | Contenu |
|-------|------|---------|
| 1 | Hook | Titre fort, question ou stat — doit donner envie de swiper |
| 2 | Problème | La douleur de l'audience |
| 3-5 | Valeur | Points clés, tips, insights (1 idée par slide) |
| 6 | Résumé | Récap en 3 bullets |
| 7 | CTA | Action claire + handle/logo |

---

## Workflow Canva MCP (prioritaire si connecté)

### Étape 1 — Récupérer le brand kit
Appelle `list-brand-kits` pour obtenir le `brand_kit_id` correspondant à la marque.
Si plusieurs brand kits → demande à l'utilisateur lequel utiliser.
Si aucun → continuer sans brand kit (le style sera appliqué manuellement).

### Étape 2 — Préparer l'outline des slides
Construis le tableau `pages` au format Canva à partir du contenu du carrousel :
```
pages: [
  { title: "[Titre slide 1]", description: "- [point 1]\n- [point 2]" },
  { title: "[Titre slide 2]", description: "- [douleur]\n- [contexte]" },
  ...
]
```
Règles de formatage obligatoires pour Canva :
- `description` : uniquement des bullets avec tirets (`-`) et `\n` entre chaque
- Pas de caractères Unicode bullet (•)
- Titres courts et percutants (5-8 mots max)

### Étape 3 — Soumettre l'outline pour révision
Appelle `request-outline-review` avec :
- `topic` : sujet du carrousel (max 150 caractères)
- `pages` : l'outline complet
- `audience` : audience cible (défaut : `"professional"`)
- `style` : style visuel selon BRAND.md → choisir parmi : `minimalist`, `playful`, `organic`, `modular`, `elegant`, `digital`, `geometric`
- `length` : `"short"` (5-7 slides) ou `"balanced"` (si plus)
- `brand_kit_id` : si disponible

**Attendre l'approbation de l'utilisateur dans le widget avant de continuer.**
Si l'utilisateur demande des modifications → mettre à jour `pages` et rappeler `request-outline-review`.

### Étape 4 — Générer le design
Après approbation, appelle `generate-design-structured` avec les mêmes paramètres.
Canva génère le design et retourne un `design_id`.

### Étape 5 — Exporter et sauvegarder dans le projet
Appelle `get-export-formats` avec le `design_id` pour vérifier les formats disponibles.
Puis `export-design` :
- Format PNG (réseaux sociaux) — toutes les pages
- Format PDF si usage print ou envoi

Après réception de l'URL d'export, télécharge le fichier dans le projet via Bash :
```bash
curl -L "[URL_EXPORT]" -o "campaigns/[date]/carousel/carousel-canva.png"
# ou pour le PDF :
curl -L "[URL_EXPORT]" -o "campaigns/[date]/carousel/carousel-canva.pdf"
```

Si l'export contient plusieurs pages (slides individuels en PNG) :
```bash
# Boucle si l'API retourne plusieurs URLs
curl -L "[URL_SLIDE_1]" -o "campaigns/[date]/carousel/slide-01.png"
curl -L "[URL_SLIDE_2]" -o "campaigns/[date]/carousel/slide-02.png"
# etc.
```

Note le chemin local + le lien Canva dans `carousel.md` :
```markdown
## Export Canva
- Design Canva : [lien direct vers le design]
- Fichier local : campaigns/[date]/carousel/carousel-canva.png
- Exporté le : [date]
```

Si le téléchargement échoue (URL expirée ou accès refusé) → afficher le lien à l'utilisateur pour téléchargement manuel.

### Étape 0 — Brief markdown (toujours produit, Canva ou non)
Avant tout appel Canva, génère et sauvegarde `campaigns/[date]/carousel/carousel.md`.
Ce fichier est la source de vérité : il sert de référence, de backup, et de brief pour tout retravail futur.

Si Canva MCP non disponible → ce brief est l'unique output.

---

## Format du brief markdown (obligatoire dans tous les cas)

Pour chaque slide, produit :
```markdown
## Slide [N] — [Rôle]

**Titre :** [texte du titre, court et percutant]
**Corps :** [texte secondaire si nécessaire, max 2 lignes]
**Visuel suggéré :** [description du visuel : icône, image, fond, etc.]
**Couleur de fond :** [hex depuis BRAND.md]
**Note design :** [instructions spécifiques]
```

---

## Output

`campaigns/[date]/carousel/carousel.md` — brief complet, toujours sauvegardé
Lien Canva + lien de téléchargement — affichés en plus si généré via MCP

---
---

# Skill — Video Script & Storyboard
# Déclenché par : /video ou étape 4 de /campaign

## Objectif
Produire un script vidéo court (30-90 sec) + storyboard textuel, adapté à LinkedIn, Instagram Reels ou TikTok.

---

## Inputs requis
- `brand/BRAND.md` — ton, voix
- `campaigns/[date]/plan.md` — message central
- Format cible : [vertical / carré] + durée cible

---

## Structure du script

### Format court (30 sec / ~90 mots)
```
[0-3s]   Hook visuel ou phrase d'accroche
[3-10s]  Problème ou contexte
[10-25s] Solution / valeur / démonstration
[25-30s] CTA
```

### Format moyen (60-90 sec / ~200-270 mots)
```
[0-5s]   Hook fort
[5-20s]  Problème développé
[20-50s] 3 points de valeur (10s chacun)
[50-80s] Preuve / résultat
[80-90s] CTA
```

---

## Format de sortie

```markdown
# Script Vidéo — [Titre]
Durée cible : [X sec]
Format : [vertical 9:16 / carré 1:1]
Canal : [LinkedIn / Instagram / TikTok]

---

## Script

| Timecode | Voix (à dire) | Visuel (à montrer) | Texte à l'écran |
|----------|---------------|---------------------|-----------------|
| 0-3s | ... | ... | ... |
| ... | ... | ... | ... |

---

## Notes de production

- **Musique :** [ambiance suggérée]
- **Rythme :** [lent / dynamique / mixte]
- **Captions :** [oui — obligatoire pour LinkedIn/Instagram]
- **CTA final :** [texte exact du bouton ou de l'appel]
```

---

## Output

`campaigns/[date]/video/script.md` — script complet
`campaigns/[date]/video/storyboard.md` — description visuelle scène par scène
