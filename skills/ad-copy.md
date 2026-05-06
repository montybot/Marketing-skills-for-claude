# Skill — Ad Copy
# Déclenché par : /adcopy ou étape optionnelle de /campaign

## Objectif
Produire toutes les variantes de textes publicitaires pour Google Ads (RSA, PMax) et Meta Ads — headlines, descriptions, extensions — avec comptage précis des caractères, angles variés et stratégie de test A/B.

> Ce skill est centré sur le TEXTE uniquement.
> Pour le brief visuel (direction artistique + specs) → utiliser `/ad` + `skills/ad-creatives.md`

---

## Inputs requis
- `brand/BRAND.md` — ton, voix, vocabulaire (obligatoire)
- `campaigns/[date]/plan.md` — message central et audience (recommandé)
- Mots-clés cibles (pour Google Ads)
- Offre principale + USP
- Plateforme : [Google Ads / Meta Ads / les deux]
- Objectif : [trafic / leads / conversion / notoriété]
- URL de destination (pour les extensions Google)

---

## Google Ads — Responsive Search Ads (RSA)

### Limites techniques
| Élément | Limite | Nombre |
|---------|--------|--------|
| Headline | 30 caractères max | Jusqu'à 15 |
| Description | 90 caractères max | Jusqu'à 4 |
| Path 1 | 15 caractères max | 1 |
| Path 2 | 15 caractères max | 1 |

Google assemble automatiquement les combinaisons — la variété des headlines est critique pour le score de qualité.

### Stratégie de rédaction RSA

**Répartir les 15 headlines sur 7 angles :**

| Angle | Nombre | Exemples de formules |
|-------|--------|---------------------|
| Bénéfice principal | 3 | "[Résultat] en [temps]", "Obtenez [bénéfice]" |
| Fonctionnalité / USP | 2 | "[Ce que le produit fait]", "Le seul [X] qui..." |
| CTA direct | 2 | "Essayez gratuitement", "Demandez un devis" |
| Social proof | 2 | "[N] clients", "Noté [X]/5", "[N]+ avis" |
| Urgence / Offre | 2 | "Offre limitée", "-[X]% jusqu'au [date]" |
| Marque | 2 | "[Nom marque] — [tagline court]" |
| Mot-clé intégré | 2 | Reprend le mot-clé cible directement |

**Stratégie de pinning (épinglage) :**
```
Position 1 (toujours affiché) → Épingler : headline marque ou bénéfice principal
Position 2 (toujours affiché) → Épingler : headline CTA ou USP fort
Position 3 (optionnel)        → Laisser libre pour test algorithmique
```
⚠ Limiter le pinning : trop d'épinglage réduit les combinaisons et détériore le score d'annonce.

**Descriptions :**
- Description 1 : Développe le bénéfice principal + élément de réassurance
- Description 2 : Preuve sociale + CTA secondaire
- Description 3 : Lève l'objection principale + garantie
- Description 4 : Offre ou urgence si applicable

**Paths :**
```
Path 1 : [Catégorie produit] — ex: "Logiciel-RH"
Path 2 : [Bénéfice ou action] — ex: "Essai-Gratuit"
```

### Dynamic Keyword Insertion (DKI)
Si les mots-clés sont fournis, proposer des variantes DKI :
```
{KeyWord:Logiciel RH} — Essai Gratuit   (30 car. max avec fallback)
Gérez vos {KeyWord:équipes} simplement  (30 car. max avec fallback)
```
Format : `{KeyWord:texte_fallback}` — le fallback s'affiche si le mot-clé est trop long.

---

## Google Ads — Performance Max (PMax)

### Limites techniques
| Élément | Limite | Nombre |
|---------|--------|--------|
| Headline court | 30 caractères | Jusqu'à 15 |
| Headline long | 90 caractères | Jusqu'à 5 |
| Description courte | 60 caractères | 1 |
| Description longue | 90 caractères | Jusqu'à 5 |

Même stratégie d'angles que RSA + les longs headlines permettent de formuler des phrases complètes.

---

## Google Ads — Extensions

### Sitelinks (liens annexes)
4 à 8 sitelinks recommandés :
```
Titre sitelink : [25 caractères max]
Description 1  : [35 caractères max]
Description 2  : [35 caractères max]
URL            : [page spécifique]
```
Sujets couvrir : pages produits, page tarifs, page contact, page témoignages, ressource gratuite.

### Callouts (accroches)
6 à 10 callouts, 25 caractères max chacun :
- Points de différenciation courts
- Garanties et réassurances
- Bénéfices non couverts dans les headlines
Exemples : "Sans engagement", "Support 7j/7", "Installation gratuite"

### Structured Snippets (extraits de site)
Choisir 1 type parmi : Services, Produits, Marques, Modèles, Destinations, Cours...
Lister 4 à 8 valeurs (25 caractères max chacune)

---

## Meta Ads — Variantes de textes

### Limites techniques
| Élément | Recommandé | Max affiché sans tronquage |
|---------|------------|---------------------------|
| Primary text | 125 caractères | ~500 avant "Voir plus" |
| Headline | 27 caractères | 40 |
| Description | 27 caractères | 30 |

Meta permet jusqu'à 5 variantes de chaque élément → activer les "Multiple Text Options" pour les tests dynamiques.

### Stratégie de rédaction Meta

**5 primary texts — 1 angle par variante :**

| Variante | Angle | Structure |
|----------|-------|-----------|
| A | Bénéfice direct | Résultat → Comment → CTA |
| B | Douleur / Problème | Situation → Agitation → Solution → CTA |
| C | Social proof | Chiffre ou citation → Bénéfice → CTA |
| D | Curiosité | Question → Intrigue → Révélation → CTA |
| E | Urgence / Offre | Offre → Limite → Bénéfice → CTA |

**5 headlines :**
- Reprennent le bénéfice principal sous 5 formulations différentes
- Tester : chiffre / question / affirmation / impératif / bénéfice émotionnel

**5 descriptions :**
- Complètent ou nuancent le headline
- Tester : garantie / social proof / objection levée / urgence / fonctionnalité clé

### Règles copy Meta
- Première ligne du primary text = hook (décide du "Voir plus")
- Pas de majuscules excessives ni de ponctuation répétée (→ refus Meta)
- Éviter : "vous", "votre" (politique Meta sur le ciblage personnel)
- Emojis selon les règles de BRAND.md

---

## Matrice de test A/B

Pour chaque campagne, documenter l'hypothèse testée :

```markdown
| Test | Variable | Variante A | Variante B | KPI mesuré |
|------|----------|------------|------------|------------|
| 1 | Angle primary text | Bénéfice | Douleur | CTR |
| 2 | Headline | Chiffre | Question | CTR + CVR |
| 3 | CTA | "Essayer" | "Découvrir" | CVR |
```

Ne tester qu'une variable à la fois par groupe d'annonces.

---

## Checklist avant livraison
- [ ] Tous les caractères comptés précisément
- [ ] 7 angles couverts pour les RSA Google (score fort)
- [ ] Stratégie de pinning documentée
- [ ] DKI avec fallback si mots-clés fournis
- [ ] Extensions Google rédigées (sitelinks, callouts, snippets)
- [ ] 5 variantes de chaque élément Meta
- [ ] Pas de "vous/votre" dans les textes Meta
- [ ] Ton cohérent avec BRAND.md
- [ ] Matrice A/B documentée avec hypothèse et KPI

---

## Output

`campaigns/[date]/ads/copy-google.md` — si Google Ads
`campaigns/[date]/ads/copy-meta.md` — si Meta Ads

Format Google :
```markdown
# Ad Copy Google — [Nom campagne]
Mots-clés cibles : [liste]
URL de destination : [URL]
Objectif : [trafic / leads / conversion]

---

## RSA — Headlines (30 car. max)

### Bénéfice principal
- [texte] ([N] car.) ← PIN position 1
- [texte] ([N] car.)
- [texte] ([N] car.)

### USP / Fonctionnalité
- [texte] ([N] car.)
- [texte] ([N] car.)

### CTA
- [texte] ([N] car.) ← PIN position 2
- [texte] ([N] car.)

### Social proof
- [texte] ([N] car.)
- [texte] ([N] car.)

### Urgence / Offre
- [texte] ([N] car.)
- [texte] ([N] car.)

### Marque
- [texte] ([N] car.)
- [texte] ([N] car.)

### Mot-clé / DKI
- [texte] ([N] car.)
- [texte] ([N] car.)

---

## RSA — Descriptions (90 car. max)
1. [texte] ([N] car.) — angle : bénéfice + réassurance
2. [texte] ([N] car.) — angle : social proof + CTA
3. [texte] ([N] car.) — angle : objection + garantie
4. [texte] ([N] car.) — angle : urgence / offre

---

## Paths
Path 1 : [texte] ([N]/15 car.)
Path 2 : [texte] ([N]/15 car.)

---

## Extensions

### Sitelinks
| Titre | Desc 1 | Desc 2 | URL |
|-------|--------|--------|-----|
| [texte] | [texte] | [texte] | [url] |

### Callouts
[texte] · [texte] · [texte] · [texte] · [texte] · [texte]

### Structured Snippets
Type : [Services / Produits / ...]
Valeurs : [valeur 1] · [valeur 2] · [valeur 3] · [valeur 4]

---

## Matrice A/B
| Test | Variable | Variante A | Variante B | KPI |
|------|----------|------------|------------|-----|
```

Format Meta :
```markdown
# Ad Copy Meta — [Nom campagne]
Objectif : [trafic / leads / conversion]
Audience : [segment]

---

## Primary Texts (125 car. recommandés)

### Variante A — Bénéfice direct
[texte complet]
([N] car.)

### Variante B — Douleur / Problème
[texte complet]
([N] car.)

### Variante C — Social proof
[texte complet]
([N] car.)

### Variante D — Curiosité
[texte complet]
([N] car.)

### Variante E — Urgence / Offre
[texte complet]
([N] car.)

---

## Headlines (27 car. recommandés)
1. [texte] ([N] car.) — chiffre
2. [texte] ([N] car.) — question
3. [texte] ([N] car.) — affirmation
4. [texte] ([N] car.) — impératif
5. [texte] ([N] car.) — bénéfice émotionnel

---

## Descriptions (27 car. recommandés)
1. [texte] ([N] car.) — garantie
2. [texte] ([N] car.) — social proof
3. [texte] ([N] car.) — objection levée
4. [texte] ([N] car.) — urgence
5. [texte] ([N] car.) — fonctionnalité clé

---

## Matrice A/B
| Test | Variable | Variante A | Variante B | KPI |
|------|----------|------------|------------|-----|
```
