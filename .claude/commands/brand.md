# /brand — Extraction du design system

## Déclencheur
Commande : `/brand`
Usage : `/brand` + URL de landing page, screenshot(s), ou description manuelle

## Ce que cette commande fait

Extrait le design system d'une marque et génère `brand/BRAND.md` — prérequis obligatoire pour toutes les autres commandes.

### Étape 1 — Réception de l'input
Accepte :
- URL d'une landing page (fetche et analyse le contenu)
- Screenshot(s) d'une page web (analyse visuelle)
- Fichier brand guide existant (PDF, image)
- Description manuelle de la marque

Si aucun input fourni → demande : "Fournis une URL, un screenshot ou décris ta marque"

### Étape 2 — Extraction
Lit : `skills/brand-extraction.md` pour le process complet

Extrait dans l'ordre :
1. **Couleurs** — primaire, secondaire, accent, fond, texte (hex + usage)
2. **Typographie** — polices, hiérarchie H1/H2/H3/body/caption
3. **Ton & Voix** — registre, vocabulaire caractéristique, mots à éviter, emojis
4. **Composants** — boutons, cartes, espaces, images, mise en page

Si `brand/references/` contient des posts → analyse aussi les formats qui performent.

Pour chaque élément non identifiable → note "À définir" et pose la question.

### Étape 3 — Confirmation
Affiche un aperçu de ce qui a été extrait et ce qui manque.
Demande confirmation avant de sauvegarder.

### Étape 4 — Output
Sauvegarde : `brand/BRAND.md` avec toutes les sections complètes

Affiche :
- Récap de ce qui a été extrait
- Ce qui est encore "À définir"
- Prochaine étape → `/campaign` ou `/social`
