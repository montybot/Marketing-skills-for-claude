# Skill — Brand Design System Extraction
# Déclenché par : /brand

## Objectif
Extraire le design system d'une landing page ou d'assets existants et produire un fichier `brand/BRAND.md` portable que tous les autres skills appelleront automatiquement.

---

## Inputs acceptés
- URL d'une landing page
- Screenshot(s) d'une page web
- Fichier de brand guide existant (PDF, image)
- Description manuelle de la marque

---

## Process d'extraction

### 1. Couleurs
Identifie et documente :
- Couleur primaire (hex + usage)
- Couleur secondaire (hex + usage)
- Couleurs d'accent (hex + usage)
- Couleurs de fond (hex + usage)
- Couleurs de texte (hex + usage)

Format de sortie :
```
PRIMARY: #XXXXXX — boutons CTA, titres principaux
SECONDARY: #XXXXXX — sous-titres, liens
ACCENT: #XXXXXX — highlights, badges
BACKGROUND: #XXXXXX — fond général
TEXT: #XXXXXX — corps de texte
```

### 2. Typographie
Identifie :
- Police(s) utilisée(s) (ou approximation si non identifiable)
- Hiérarchie : H1 / H2 / H3 / body / caption
- Styles : bold, italic, weight typique

### 3. Ton & Voix
Analyse le copywriting existant et documente :
- Registre (formel / casual / expert / inspirant / direct)
- Vocabulaire caractéristique (mots qu'ils utilisent souvent)
- Vocabulaire à éviter
- Longueur de phrases typique
- Utilisation des emojis (oui/non/lesquels)
- Ponctuation caractéristique

### 4. Composants & Patterns
Liste les patterns visuels récurrents :
- Style des boutons (arrondi, couleur, texte)
- Style des cartes/sections
- Utilisation des espaces blancs
- Style des images (photos, illustrations, icônes)
- Mise en page typique (colonnes, grilles)

### 5. Références performers
Si des exemples de posts sont fournis dans `brand/references/` :
- Analyse ce qui fonctionne (format, longueur, hook, structure)
- Documente les patterns récurrents
- Note les CTA qui ont performé

---

## Output — brand/BRAND.md

Produit un fichier structuré avec toutes les sections ci-dessus.
Format : Markdown avec sections claires que les autres skills peuvent parser facilement.

---

## Instructions pour Claude

1. Lis l'input (URL, image, description)
2. Extrait chaque élément du design system
3. Pour ce qui n'est pas visible/identifiable → note "À définir" et pose la question
4. Génère `brand/BRAND.md` avec le template ci-dessous
5. Affiche un résumé de ce qui a été extrait et ce qui manque
6. Demande confirmation avant de sauvegarder

---

## Template de sortie — brand/BRAND.md

```markdown
# Brand Design System — [Nom de la marque]
Généré le : [date]
Source : [URL ou description de la source]

---

## 🎨 Palette de couleurs

| Rôle | Hex | Usage |
|------|-----|-------|
| Primary | #XXXXXX | ... |
| Secondary | #XXXXXX | ... |
| Accent | #XXXXXX | ... |
| Background | #XXXXXX | ... |
| Text | #XXXXXX | ... |

---

## 🔤 Typographie

- **Titre principal (H1)** : [Police], [weight], [taille approximative]
- **Sous-titre (H2)** : [Police], [weight]
- **Corps** : [Police], regular, [taille approximative]
- **Caption** : [Police], [weight]

---

## 🗣️ Voice & Tone

**Registre :** [formel / casual / expert / inspirant]
**Style :** [description en 1-2 phrases]

**Mots caractéristiques :** [liste]
**Mots à éviter :** [liste]
**Emojis :** [oui, lesquels / non]
**Structure de phrase :** [courte et directe / longue et narrative / ...]

**Exemple de formulation typique :**
> [Exemple de phrase dans le ton de la marque]

---

## 🧩 Composants visuels

- **Boutons CTA :** [style, couleur, texte typique]
- **Cartes :** [style, ombre, bords]
- **Images :** [photos / illustrations / icônes — style]
- **Espaces :** [aéré / dense]
- **Mise en page :** [grille, colonnes typiques]

---

## 📊 Références performers

### Formats qui marchent
[À remplir avec brand/references/]

### Structure de post typique
[Hook / Corps / CTA]

### CTA qui convertissent
[Liste]
```
