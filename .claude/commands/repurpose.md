# /repurpose — Repurposing engine

## Déclencheur
Commande : `/repurpose`
Usage : `/repurpose` + contenu source (fichier .md, texte collé, ou URL)

## Ce que cette commande fait

Transforme un contenu long en 10 formats courts adaptés à chaque canal — LinkedIn, X, Instagram, Email, Carousel, Reels, Story, Infographic, Ad copy — avec une matrice de publication complète.

> Ré-angle, ne raccourcit pas. Chaque format a sa propre logique.

### Étape 1 — Validation
Si non précisé, pose 2 questions :
- Quel est le contenu source ? (fichier .md, texte à coller, ou URL)
- Quels canaux cibler ? (sinon : lire BRAND.md pour les canaux actifs)

### Étape 2 — Analyse du contenu source
Lit : `skills/repurposing-engine.md`

Extraire du contenu source :
- Message central (1 phrase)
- 3-7 insights clés
- Stats et données (avec sources)
- Citations memorables
- Angle de tension (paradoxe ou friction centrale)
- Conseil actionnable principal

### Étape 3 — Sélection des formats
Selon les canaux actifs dans BRAND.md, sélectionner les 10 formats les plus pertinents parmi :
LinkedIn post · Thread X · 3 tweets solos · Email newsletter · Instagram post · Carousel · Script Reels/TikTok · Story sequence · Infographic brief · Ad copy

Si un format n'est pas pertinent (pas de données → pas d'infographic), le remplacer par une variante utile.

### Étape 4 — Production
Produit chaque format avec son propre angle :
- **LinkedIn** → storytelling + crédibilité
- **Thread X** → tension + étapes + résolution
- **Tweets solos** → 3 punchlines extraites, espacées dans le temps
- **Email** → personnel + actionnable + lien vers source
- **Instagram** → quote ou stat + 3-5 hashtags
- **Carousel** → brief markdown d'abord, Canva si disponible
- **Reels** → hook < 3s + structure 60s + texte à l'écran
- **Story** → 3-5 slides, 1 point par slide
- **Infographic** → brief designer avec hiérarchie visuelle
- **Ad copy** → 3 headlines + 1 primary text depuis l'angle le plus fort

### Étape 5 — Matrice de publication
Produit un plan de diffusion J → J+21 :
- Ordre : flagship en 1er, dérivés en cascade
- Règle : pas le même message sur 2 canaux le même jour
- Timing optimal par canal selon BRAND.md

### Étape 6 — Output
Crée le dossier : `campaigns/YYYY-MM-DD_repurpose-[slug]/`
Sauvegarde un fichier par format + `matrix.md`

Affiche :
- Message central extrait
- Les 3 insights les plus forts retenus
- Aperçu de la matrice de publication (J à J+21)
- Formats produits (liste avec chemin de fichier)
