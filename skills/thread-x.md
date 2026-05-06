# Skill — Thread X (Twitter)
# Déclenché par : /thread ou étape optionnelle de /campaign

## Objectif
Produire un thread X haute engagement : hook irrésistible, développement structuré, dernier tweet CTA — on-brand et optimisé pour le partage.

---

## Inputs requis
- `brand/BRAND.md` — ton, voix, règles emojis (obligatoire)
- `campaigns/[date]/plan.md` — contexte stratégique (si /campaign)
- Sujet ou post source (si standalone)
- Format souhaité : [how-to / story / liste / analyse / contre-intuition]

---

## Contraintes techniques X
- **280 caractères max par tweet** (compter les espaces, emojis = 2 caractères, URLs = 23 caractères)
- **Longueur recommandée** : 8 à 15 tweets (under 8 = pas assez de valeur, over 20 = abandon)
- **Numérotation** : `1/` au début du premier tweet, ou `[N/total]` selon le style de la marque
- **Médias** : mentionner si une image ou vidéo est recommandée par tweet
- **Le tweet 1 doit fonctionner seul** : il est affiché sans le reste dans les timelines

---

## Formats et leurs structures

### Format 1 — How-to (le plus partagé)
```
Tweet 1  : Promesse + résultat attendu ("Voici comment [résultat] en [temps/étapes]")
Tweet 2  : Contexte / pourquoi c'est important
Tweets 3-N : 1 étape par tweet, numérotée
Tweet N-1 : Erreur commune à éviter
Tweet N  : Récap + CTA
```

### Format 2 — Storytelling
```
Tweet 1  : Début in medias res — scène qui accroche ("Il y a 2 ans, j'ai perdu...")
Tweet 2  : Contexte / qui je suis / la situation
Tweets 3-6 : La crise, l'obstacle, le tournant
Tweets 7-9 : La solution, l'apprentissage
Tweet 10 : La leçon en 1 phrase
Tweet N  : CTA ("Si cette histoire t'a parlé, RT le tweet 1")
```

### Format 3 — Liste de valeur
```
Tweet 1  : Promesse de la liste ("X [ressources/outils/tips] que [audience cible]...")
Tweets 2-N : 1 item par tweet avec contexte (pas juste un nom)
Tweet N  : Récap en bullets + CTA
```

### Format 4 — Analyse / Décryptage
```
Tweet 1  : Observation surprenante ou données contre-intuitives
Tweet 2  : "Voici pourquoi c'est important..."
Tweets 3-7 : Analyse par angle (économique, psychologique, marché...)
Tweet 8  : Implications / ce que ça change
Tweet N  : Conclusion + question ouverte pour les réponses
```

### Format 5 — Contre-intuition
```
Tweet 1  : Affirmation qui choque ("Arrête de [conseil classique]. Voici pourquoi...")
Tweet 2  : La croyance commune expliquée
Tweets 3-6 : Démontage argument par argument
Tweet 7  : Ce qui marche vraiment
Tweet N  : CTA + invitation à débattre
```

---

## Process

### 1. Choisir le format
Selon l'objectif :
- Éduquer → How-to ou Liste
- Inspirer → Storytelling
- Positionner → Analyse ou Contre-intuition
- Engager un débat → Contre-intuition

### 2. Rédiger le tweet 1 (hook) — le plus important
Teste 3 versions différentes du hook :
- Version A : Stat ou chiffre surprenant
- Version B : Question directe à l'audience
- Version C : Affirmation forte / promesse de valeur

Règles du hook parfait :
- Crée une boucle ouverte (donne envie de lire la suite)
- Contient le bénéfice ou la transformation promise
- Fonctionne seul dans la timeline
- Pas de "Dans ce thread..." — commence in medias res

### 3. Développer tweet par tweet
- 1 idée par tweet, pas plus
- Finir chaque tweet sur une légère tension → donne envie du suivant
- Varier la longueur (certains courts = punch, certains longs = développement)
- Alterner affirmations et questions pour maintenir l'engagement

### 4. Rédiger le dernier tweet
Structure recommandée :
```
Récap de la valeur en 2-3 bullets
↓
CTA principal (follow / RT / répondre avec X)
↓
Optionnel : lien vers ressource ou landing page
```

### 5. Vérifier chaque tweet
- [ ] ≤ 280 caractères (compter précisément)
- [ ] 1 seule idée par tweet
- [ ] Ton cohérent avec BRAND.md
- [ ] Emojis selon les règles de la marque
- [ ] Pas de jargon non nécessaire
- [ ] Pas de "Dans ce thread" dans le tweet 1

### 6. Suggérer les médias
Pour chaque tweet où une image renforcerait le message, proposer :
- Type de visuel (data viz, capture d'écran, illustration, photo)
- Source suggérée si applicable
- Format recommandé (1:1, 16:9, texte sur fond)

---

## Output

`campaigns/[date]/threads/thread-[sujet].md`

Format :
```markdown
# Thread X — [Titre]
Format : [how-to / story / liste / analyse / contre-intuition]
Sujet : [sujet]
Audience : [cible]
Objectif : [engagement / notoriété / trafic / leads]
Nombre de tweets : [N]

---

## Hook — 3 versions

**Version A :** [texte] ([N] caractères)
**Version B :** [texte] ([N] caractères)
**Version C :** [texte] ([N] caractères)

→ **Recommandé :** Version [X] — [pourquoi]

---

## Thread complet

**[1/N]**
[texte du tweet 1 — version recommandée]
📎 Média suggéré : [description ou "aucun"]
Caractères : [N]/280

---

**[2/N]**
[texte]
Caractères : [N]/280

---

[... suite des tweets ...]

---

**[N/N]**
[dernier tweet — récap + CTA]
Caractères : [N]/280

---

## Variantes

### Version courte (5 tweets)
[Version condensée pour les jours de moindre engagement]

### Premier tweet seul (pour test)
[Le hook utilisable en post simple si le thread ne performe pas]
```
