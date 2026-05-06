# Skill — Landing Page
# Déclenché par : /landing ou étape optionnelle de /campaign

## Objectif
Produire le copywriting complet d'une landing page haute conversion, structuré section par section, on-brand — avec option de génération HTML/CSS via le skill frontend-design.

---

## Inputs requis
- `brand/BRAND.md` — palette, typo, ton, voix (obligatoire)
- `campaigns/[date]/plan.md` — contexte stratégique (si /campaign)
- Objectif de la page : [capture leads / vente directe / inscription / démo / téléchargement]
- Audience cible
- Offre principale (produit, service, lead magnet...)

---

## Structure type d'une landing page haute conversion

### Section 1 — Hero
```
Headline    : [bénéfice principal en 6-10 mots, pas une description]
Subheadline : [développe le bénéfice, lève la principale objection, 20-30 mots]
CTA primaire : [verbe d'action + bénéfice immédiat — ex: "Obtenir mon accès gratuit"]
Preuve rapide : [stat, nombre de clients, garantie — 1 ligne]
Visuel hero : [description du visuel idéal : mockup, photo, illustration]
```

### Section 2 — Problème / Situation
```
Hook : [phrase qui nomme la douleur exacte de l'audience]
3 symptômes : [ce que l'audience vit au quotidien]
Conséquence : [ce qui se passe si rien ne change]
```

### Section 3 — Solution / Positionnement
```
Transition : ["Et si..." / "Il existe une meilleure façon..."]
Présentation du produit/service en 2-3 phrases
Proposition de valeur unique (UVP) : [ce qui différencie]
```

### Section 4 — Bénéfices / Fonctionnalités
Format recommandé : 3 à 6 items, chacun avec :
```
Icône/emoji : [suggestion]
Titre bénéfice : [résultat, pas fonctionnalité]
Description : [2 lignes max — comment ça marche + ce que ça change]
```

### Section 5 — Preuve sociale
Choisir 2-3 formats parmi :
- Témoignages (nom, rôle, entreprise, citation + résultat chiffré)
- Logos clients / partenaires
- Stats / chiffres clés (ex: "4 200 freelances utilisent X")
- Cas d'usage avant/après

### Section 6 — Comment ça marche
3 étapes simples :
```
Étape 1 : [action simple]
Étape 2 : [ce qui se passe]
Étape 3 : [résultat obtenu]
```

### Section 7 — Offre / Pricing (si applicable)
```
Nom de l'offre
Prix (et référence si remise)
Liste des inclus (bullets)
Garantie / sans risque
CTA secondaire
```

### Section 8 — FAQ
5-7 questions qui lèvent les objections restantes :
- Objection prix ("Est-ce que ça vaut le coup ?")
- Objection temps ("Combien de temps ça prend ?")
- Objection confiance ("Est-ce que ça marche pour moi ?")
- Objection engagement ("Et si ça ne me convient pas ?")
- Questions pratiques spécifiques au produit

### Section 9 — CTA final
```
Titre : [récapitule la transformation promise]
Sous-titre : [urgence ou rareté si applicable]
CTA : [identique au CTA hero]
Réassurance : [garantie, sans CB, sans engagement...]
```

---

## Process

### 1. Analyser le contexte
- Lire BRAND.md → ton, vocabulaire, couleurs
- Identifier l'objectif de conversion et la place dans le funnel
- Définir la promesse principale (transformation avant/après)

### 2. Rédiger le copy section par section
Dans l'ordre de la structure ci-dessus.
Principe directeur : chaque section répond à une question implicite du visiteur :
- Hero → "C'est pour moi ?"
- Problème → "Ils me comprennent ?"
- Solution → "Ça peut vraiment m'aider ?"
- Bénéfices → "Qu'est-ce que j'y gagne concrètement ?"
- Preuve → "D'autres ont eu des résultats ?"
- Comment ça marche → "C'est simple ?"
- FAQ → "Quels sont les risques ?"
- CTA final → "Qu'est-ce que je dois faire maintenant ?"

### 3. Optimiser les CTAs
- 1 seul objectif de conversion par page
- CTA principal répété 3 fois (hero, milieu, fin)
- Texte du bouton : verbe d'action + bénéfice (jamais "Envoyer" ou "Cliquer")

### 4. Checklist conversion
- [ ] Headline = bénéfice (pas description du produit)
- [ ] Aucun jargon non compris par l'audience
- [ ] Chaque section peut être lue en < 10 secondes
- [ ] Au moins 3 éléments de preuve sociale
- [ ] Toutes les objections principales levées dans la FAQ
- [ ] CTA visible sans scroll sur mobile (above the fold)
- [ ] Ton cohérent avec BRAND.md

### 5. Génération HTML (optionnel)
Si l'utilisateur veut le code :
→ Passer le brief complet au skill `frontend-design` pour générer le HTML/CSS
→ Appliquer la palette et typographie de BRAND.md
→ Design responsive mobile-first

---

## Output

`campaigns/[date]/landing/copy.md` — copy complet section par section
`campaigns/[date]/landing/index.html` — page HTML si génération code demandée

Format du copy.md :
```markdown
# Landing Page — [Nom campagne]
Objectif : [conversion cible]
Audience : [segment]
URL cible : [si connue]

---

## Hero
**Headline :** [texte]
**Subheadline :** [texte]
**CTA :** [texte du bouton]
**Preuve rapide :** [texte]
**Visuel :** [description]

## Problème
...

## [Suite des sections]
...

---

## Notes SEO
- Title tag suggéré : [texte]
- Meta description : [texte]
- H1 : [reprend le headline]
```
