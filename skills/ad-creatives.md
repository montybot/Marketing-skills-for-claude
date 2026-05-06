# Skill — Ad Creatives Brief
# Déclenché par : /ad ou étape optionnelle de /campaign

## Objectif
Produire des briefs créatifs visuels complets pour Meta Ads et Google Display — copy, direction artistique, specs techniques — prêts à envoyer à un designer ou motion designer.

---

## Inputs requis
- `brand/BRAND.md` — palette, typo, ton, voix (obligatoire)
- `campaigns/[date]/plan.md` — message central et audience (recommandé)
- Plateforme cible : [Meta / Google Display / les deux]
- Objectif de la pub : [awareness / trafic / leads / conversion / retargeting]
- Offre ou message principal
- Budget d'indication (oriente le nombre de variantes)

---

## Plateformes et spécifications techniques

### Meta Ads

| Format | Ratio | Dimensions | Poids max | Durée vidéo |
|--------|-------|-----------|-----------|-------------|
| Feed image | 1:1 ou 4:5 | 1080×1080 / 1080×1350 | 30 Mo | — |
| Feed vidéo | 4:5 | 1080×1350 | 4 Go | 1s–240min |
| Stories / Reels | 9:16 | 1080×1920 | 4 Go | 1s–60s |
| Carrousel | 1:1 | 1080×1080 (par carte) | 30 Mo/carte | — |

Limites copy Meta :
- **Primary text** : 125 caractères recommandés (tronqué au-delà sans "Voir plus")
- **Headline** : 27 caractères recommandés, 40 max
- **Description** : 27 caractères recommandés
- **CTA bouton** : choisir parmi — En savoir plus / S'inscrire / Acheter / Télécharger / Obtenir un devis / Réserver / Contacter / S'abonner

### Google Display — Responsive Display Ads (RDA)

| Élément | Limite | Nombre max |
|---------|--------|-----------|
| Short headline | 15 caractères | 5 |
| Long headline | 90 caractères | 1 |
| Description | 90 caractères | 5 |
| Business name | 25 caractères | 1 |
| Image paysage | 1,91:1 — 1200×628 min | 15 |
| Image carrée | 1:1 — 1200×1200 min | 15 |
| Logo carré | 1:1 — 1200×1200 min | 5 |
| Logo paysage | 4:1 — 1200×300 min | 5 |

Google assemble automatiquement les éléments — prévoir toutes les combinaisons possibles.

---

## Structure du brief créatif

### Pour chaque publicité, produire :

#### 1. Concept créatif
```
Angle retenu : [rationnel / émotionnel / social proof / urgence / curiosité]
Idée centrale : [ce que la pub doit faire ressentir en 1 phrase]
Promesse visuelle : [ce que l'audience voit et comprend en < 3 secondes]
```

#### 2. Direction artistique
```
Plan visuel :
  Premier plan : [sujet principal — produit, personne, situation]
  Arrière-plan : [contexte, décor, fond]
  Texte à l'écran : [si overlay — police, position, couleur]

Style visuel :
  Ambiance : [lifestyle / studio / illustration / typographique / UGC]
  Couleurs dominantes : [hex depuis BRAND.md + justification]
  Typographie : [depuis BRAND.md + taille, graisse]

Pour les vidéos :
  Durée : [6s / 15s / 30s]
  Structure : [hook visuel → problème → solution → CTA]
  Son : [musique d'ambiance / voix off / silence + captions obligatoires]
  Premiers 3 secondes : [décrire précisément — c'est là que tout se joue]
```

#### 3. Copy (textes)
Adapté selon la plateforme (voir limites ci-dessus).

#### 4. Variantes A/B
Minimum 2 variantes par format pour permettre les tests :
- Variante A : angle X
- Variante B : angle Y (même format, accroche ou visuel différent)

#### 5. Notes de production
```
Fichiers à livrer : [formats, extensions, résolutions]
Texte modifiable : [oui/non — fichier source requis ?]
Délai : [si connu]
Outil de référence : [Figma / Photoshop / Canva / After Effects]
```

---

## Process

### 1. Définir l'angle créatif
Selon l'objectif de la campagne, choisir l'angle dominant :

| Objectif | Angles recommandés |
|----------|-------------------|
| Awareness | Émotionnel, curiosité, surprise |
| Trafic | Bénéfice direct, curiosité, liste |
| Leads | Preuve sociale, urgence, bénéfice |
| Conversion | Urgence, offre, social proof, objection levée |
| Retargeting | Rappel produit, urgence, remise, réassurance |

### 2. Rédiger le copy par plateforme

**Meta — séquence de rédaction :**
1. Primary text : accroche + développement + CTA textuel
2. Headline : reformule le bénéfice principal en < 27 caractères
3. Description : précise l'offre ou lève une objection
4. Sélectionner le bouton CTA le plus approprié

**Google Display — séquence de rédaction :**
1. Short headlines (×5) : varier les angles, 15 caractères max chacun
2. Long headline (×1) : combinaison de 2 short headlines, 90 caractères
3. Descriptions (×5) : varier les bénéfices et preuves, 90 caractères max
4. Business name : nom de marque exact

### 3. Direction artistique
- Décrire le visuel comme un brief à un designer : précis, actionnable
- Spécifier ce qui doit être visible dans les premières secondes
- Indiquer les éléments non négociables (logo, couleur, produit)
- Pour la vidéo : décrire scène par scène avec timecodes

### 4. Produire les variantes
Minimum 2 variantes par format :
- Varier l'angle créatif (pas juste changer la couleur)
- Conserver les éléments de marque constants
- Documenter l'hypothèse testée pour chaque variante

### 5. Checklist avant livraison
- [ ] Specs techniques respectées (dimensions, poids, durée)
- [ ] Copy dans les limites de caractères
- [ ] Logo et couleurs conformes à BRAND.md
- [ ] CTA clair et unique par publicité
- [ ] Minimum 2 variantes A/B par format
- [ ] Brief direction artistique compréhensible par un designer externe
- [ ] Captions prévues pour les vidéos (80% des vues sans son sur Meta)

---

## Output

`campaigns/[date]/ads/brief-meta.md` — si Meta ciblé
`campaigns/[date]/ads/brief-google-display.md` — si Google Display ciblé

Format par publicité :
```markdown
# Ad Brief — [Nom de la publicité]
Plateforme : [Meta / Google Display]
Format : [Feed / Stories / RDA / ...]
Objectif : [awareness / leads / conversion / retargeting]
Variante : [A / B]
Angle créatif : [rationnel / émotionnel / social proof / urgence]

---

## Concept
**Idée centrale :** [phrase]
**Promesse visuelle :** [ce que l'audience comprend en 3 secondes]

---

## Direction artistique
**Visuel :** [description précise]
**Ambiance :** [style, couleurs, typographie]
**Texte à l'écran :** [si applicable]
**Notes production :** [outil, formats à livrer]

---

## Copy

### Meta
**Primary text :** [texte] ([N]/125 caractères recommandés)
**Headline :** [texte] ([N]/27 caractères recommandés)
**Description :** [texte] ([N]/27 caractères recommandés)
**CTA bouton :** [En savoir plus / S'inscrire / ...]

### Google Display
**Short headlines :**
1. [texte] ([N]/15 car.)
2. [texte] ([N]/15 car.)
3. [texte] ([N]/15 car.)
4. [texte] ([N]/15 car.)
5. [texte] ([N]/15 car.)

**Long headline :** [texte] ([N]/90 car.)

**Descriptions :**
1. [texte] ([N]/90 car.)
2. [texte] ([N]/90 car.)
3. [texte] ([N]/90 car.)

**Business name :** [texte] ([N]/25 car.)

---

## Hypothèse A/B
**Cette variante teste :** [angle / visuel / copy / CTA]
**KPI à surveiller :** [CTR / CPL / ROAS / taux de conversion]
```
