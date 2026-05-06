# Skill — Repurposing Engine
# Déclenché par : /repurpose ou étape optionnelle de /campaign

## Objectif
Transformer un contenu long (article, podcast, vidéo, webinaire, post flagship) en 10 formats courts adaptés à chaque canal — en ré-anglant, pas en raccourcissant. Chaque format a sa propre logique, son propre angle, son propre ton.

---

## Inputs requis
- Contenu source (fichier .md / texte collé / URL)
- Type de contenu source : [article / podcast / vidéo / webinaire / post LinkedIn / autre]
- Canaux cibles (optionnel — sinon lire BRAND.md)
- `brand/BRAND.md` — ton, voix, canaux actifs

---

## Étape 1 — Analyse du contenu source

Lire et extraire :

| Élément | Description |
|---------|-------------|
| **Message central** | En 1 phrase — ce que le contenu dit de plus important |
| **Insights clés** | 3-7 idées fortes, counter-intuitives ou actionnables |
| **Stats et données** | Chiffres avec source (à réutiliser tels quels) |
| **Citations memorables** | Verbatims ou formulations frappantes |
| **Angle de tension** | Le paradoxe ou la friction au cœur du sujet |
| **Conseil actionnable** | La chose concrète que l'audience peut faire |
| **Pain points adressés** | Ce que le contenu résout |

Ne pas résumer — extraire les éléments les plus forts pour les réutiliser.

---

## Étape 2 — Sélection des formats

Choisir les formats les plus pertinents selon le contenu et les canaux actifs dans BRAND.md.

| # | Format | Idéal pour | Angle dominant |
|---|--------|------------|----------------|
| 1 | **LinkedIn post** | Tout contenu avec insights business | Storytelling + crédibilité |
| 2 | **Thread X** | Sujets avec étapes, tension ou débat | Hook + tension + résolution |
| 3 | **3 tweets solos** | Citations extractibles | Punchline + réaction |
| 4 | **Email newsletter** | Contenu éducatif ou valeur pratique | Personnel + actionnable |
| 5 | **Instagram post** | Quote forte ou stat visuelle | Émotion + hashtags |
| 6 | **Carousel (5-7 slides)** | Contenu pédagogique séquentiel | Éducatif + progression |
| 7 | **Script Reels / TikTok (60s)** | Contenu avec arc narratif | Hook visuel + punch final |
| 8 | **Story sequence (3-5 slides)** | Contenu avec étapes ou tips | Visuel + rapide |
| 9 | **Infographic brief** | Contenu avec données ou processus | Données + hiérarchie |
| 10 | **Ad copy** | Contenu avec bénéfice clair et cible définie | Bénéfice + CTA |

Si certains formats ne sont pas pertinents (pas de données → pas d'infographic, pas de canal Meta → pas de Reels), les remplacer par des variantes utiles.

---

## Étape 3 — Production format par format

### Format 1 — LinkedIn post
Règles : `skills/social-content.md`
- Hook sur la 1ère ligne (chiffre / question / affirmation forte)
- 1200-1800 caractères
- Angle : storytelling ou insight contre-intuitif tiré du contenu source
- CTA en dernière ligne
- Pas de lien dans le post (en commentaire)

### Format 2 — Thread X
Règles : `skills/thread-x.md`
- 8-12 tweets
- Tweet 1 = hook seul (280 car. max, 3 versions)
- Structure : tension → développement → résolution → CTA
- Angle : les étapes cachées, le débat, ou la liste des insights

### Format 3 — 3 tweets solos
- Extraire les 3 citations ou formulations les plus fortes du contenu source
- Chaque tweet : 1 idée, 1 punch, 280 car. max
- Espacement suggéré : J+2, J+5, J+10 après le post flagship

### Format 4 — Email newsletter
Règles : `skills/email-marketing.md`
- Section autonome de 150-250 mots
- Structure : contexte → insight → conseil actionnable → lien vers contenu complet
- Ton : direct, personnel, 1 seul CTA
- Peut s'intégrer dans une newsletter existante comme bloc "Cette semaine"

### Format 5 — Instagram post
Règles : `skills/social-content.md`
- 150-300 caractères
- 1 idée forte : stat, citation ou question
- 3-5 hashtags thématiques (pas de hashtags génériques)
- Pensé pour accompagner un visuel fort

### Format 6 — Carousel (5-7 slides)
Règles : `skills/carousel-video.md`
- Slide 1 : hook — la promesse ou la tension
- Slides 2-6 : 1 insight ou étape par slide
- Dernière slide : CTA + lien ou handle
- Brief markdown produit en premier (Canva si disponible)

### Format 7 — Script Reels / TikTok (60s)
Structure obligatoire :
```
[0-3s]   Hook visuel — action ou phrase qui arrête le scroll
[3-10s]  Promesse — "Dans cette vidéo tu vas apprendre..."
[10-50s] Développement — 3 points max, 1 exemple concret
[50-60s] Punch final + CTA — "Sauvegarde ça" / "Commente X"
```
- Ton oral, phrases courtes (max 10 mots à l'écrit)
- Inclure : texte à l'écran suggéré + éléments visuels / B-roll

### Format 8 — Story sequence (3-5 slides)
- Slide 1 : question ou affirmation choc
- Slides 2-4 : 1 point par slide (texte court + visuel)
- Slide 5 : CTA + swipe up ou lien
- Format : vertical 9:16, texte lisible en 2-3 secondes par slide

### Format 9 — Infographic brief
Règles : `skills/infographic.md`
- Titre accrocheur (formulation du contenu source)
- 3-5 données ou étapes extraites
- Hiérarchie visuelle : titre → insights → source
- Type recommandé selon le contenu : liste / processus / comparaison / timeline
- Brief markdown complet pour un designer ou Canva

### Format 10 — Ad copy
Règles : `skills/ad-copy.md`
- Extraire le bénéfice le plus clair du contenu source
- Produire :
  - 3 headlines Google (30 car. max) — angles : bénéfice / curiosité / social proof
  - 1 primary text Meta (125 car. recommandés) — angle le plus fort
  - 1 description Meta (27 car.)
- Mentionner le contenu source comme preuve de crédibilité si pertinent

---

## Étape 4 — Matrice de publication

Produire un plan de diffusion suggéré :

```markdown
## Matrice de publication — [Titre du contenu source]

| Jour | Format | Canal | Angle / Note |
|------|--------|-------|--------------|
| J   | Contenu flagship | [Canal principal] | Publication originale |
| J+1 | LinkedIn post | LinkedIn | Insight #1 |
| J+2 | Tweet solo #1 | X | Citation forte |
| J+3 | Story sequence | Instagram | 3 tips extraits |
| J+5 | Thread X | X | Débat ou étapes |
| J+7 | Email newsletter | Email | Section valeur + lien |
| J+10 | Carousel | Instagram / LinkedIn | Version pédagogique |
| J+12 | Tweet solo #2 | X | Stat ou angle |
| J+14 | Reels script | Instagram / TikTok | Version 60s |
| J+21 | Tweet solo #3 | X | Rappel ou relance |
```

Règles d'espacement :
- Jamais le même message sur 2 canaux le même jour
- Attendre 48h minimum entre 2 posts sur le même canal
- Le flagship est publié en 1er — les dérivés pointent vers lui si pertinent

---

## Checklist avant livraison
- [ ] Message central extrait en 1 phrase
- [ ] Insights clés identifiés (3-7)
- [ ] Chaque format a son propre angle (pas de copié-collé)
- [ ] Ton adapté au canal (BRAND.md)
- [ ] Matrice de publication complète
- [ ] Brief carousel en markdown (avant tout appel Canva)
- [ ] Tweets solos : 1 seule idée par tweet, 280 car. max
- [ ] Script Reels : hook < 3 secondes

---

## Output

```
campaigns/YYYY-MM-DD_repurpose-[slug]/
├── matrix.md              ← matrice de publication + vue d'ensemble
├── linkedin-post.md       ← post flagship LinkedIn
├── thread-x.md            ← thread complet + 3 versions du hook
├── tweets-solos.md        ← 3 tweets espacés J+2/J+5/J+10
├── email-section.md       ← bloc newsletter prêt à coller
├── instagram-post.md      ← caption + hashtags
├── carousel/
│   └── carousel.md        ← brief markdown (+ Canva si disponible)
├── reels-script.md        ← script 60s + texte à l'écran
├── story-sequence.md      ← 3-5 slides story
├── infographic-brief.md   ← structure + données + brief designer
└── ad-copy.md             ← headlines + primary text
```

Format du fichier `matrix.md` :
```markdown
# Repurposing — [Titre du contenu source]
Source : [type + lien ou chemin]
Date : [YYYY-MM-DD]

## Message central
[1 phrase]

## Insights extraits
1. [insight 1]
2. [insight 2]
3. [insight 3]

## Formats produits
[tableau récapitulatif]

## Matrice de publication
[tableau J / J+1 / J+2...]
```
