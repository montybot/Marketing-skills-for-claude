# Skill — Brief Generator
# Déclenché par : /brief

## Objectif
Transformer une idée vague, une note ou une conversation en brief marketing complet et structuré — prêt à alimenter `/campaign`, `/plan` ou n'importe quel skill du stack.

La valeur de ce skill est double :
1. **Extraire** ce que l'utilisateur sait mais n'a pas formulé
2. **Compléter** ce qu'il ne sait pas encore (KPIs, angle, niveau de conscience de l'audience)

---

## Inputs requis
- Idée de départ (phrase, notes, bullet points, contexte brut)
- `brand/BRAND.md` — pour pré-remplir audience, canaux, ton (évite les questions redondantes)

---

## Étape 1 — Analyse de l'input

Identifier ce qui est présent et ce qui manque :

| Champ | Présent ? | Source possible |
|-------|-----------|-----------------|
| Objectif | oui / non | Explicite ou à déduire du contexte |
| Produit / offre | oui / non | Explicite ou à préciser |
| Audience | oui / non | Explicite ou depuis BRAND.md |
| Message clé | oui / non | À construire |
| Canaux | oui / non | Explicite ou depuis BRAND.md |
| Deadline | oui / non | Explicite ou à demander |
| KPIs | oui / non | À recommander selon l'objectif |
| Contraintes | oui / non | À demander si besoin |

Pré-remplir automatiquement depuis `brand/BRAND.md` : audience, canaux, ton, codes visuels.
Ne pas re-poser ces questions si elles sont déjà renseignées dans BRAND.md.

---

## Étape 2 — Questions de clarification

**Maximum 7 questions, jamais plus.** Groupées en blocs thématiques. Ne poser que ce qui est vraiment manquant.

### Bloc 1 — L'offre (si absent)
- Qu'est-ce qu'on vend exactement ? (produit, service, événement, contenu...)
- Y a-t-il une offre spéciale, un prix ou une condition particulière ?

### Bloc 2 — L'objectif (si vague)
- Quel est le résultat concret attendu ? (ventes, leads, inscriptions, notoriété...)
- D'ici quelle date ?

### Bloc 3 — L'audience (si non couverte par BRAND.md)
- À qui s'adresse cette campagne précisément ?
- Quel est leur problème principal que cette offre résout ?

### Bloc 4 — Les contraintes (si absent)
- Y a-t-il des contraintes à connaître ? (budget, ressources visuelles, ton à éviter, limites légales...)

Reformuler chaque réponse vague avant de passer à l'étape suivante :
- "augmenter mes ventes" → "Objectif : conversion — X ventes ou X leads qualifiés avant [date]"
- "les gens qui veulent progresser" → construire un profil précis avec douleur + désir

---

## Étape 3 — Niveau de conscience de l'audience

Situer l'audience sur l'échelle de conscience — cela détermine l'angle de message :

| Niveau | Description | Angle copy recommandé |
|--------|-------------|----------------------|
| **1 — Inconscient** | Ne sait pas qu'il a ce problème | Éduquer — nommer le problème |
| **2 — Conscient du problème** | Sait qu'il a un problème, ne cherche pas encore | Amplifier la douleur + proposer le cadre |
| **3 — Conscient de la solution** | Cherche activement une solution | Positionner votre approche comme la bonne |
| **4 — Conscient du produit** | Compare les options disponibles | Différencier + preuves sociales |
| **5 — Le plus conscient** | Prêt à acheter, cherche la meilleure offre | Offre + urgence + garantie |

Situer l'audience au bon niveau pour orienter le message clé et les angles créatifs.

---

## Étape 4 — Formulation du message clé

Construire le message central en une phrase selon la formule :
```
[Audience] peut [résultat désiré] sans [obstacle principal] grâce à [différenciateur].
```

Ou en version bénéfice direct :
```
[Résultat concret] pour [audience] en [durée / contexte].
```

Choisir l'angle dominant parmi :
- **Bénéfice** — ce que l'audience gagne
- **Douleur** — ce qu'elle évite ou arrête de subir
- **Curiosité** — ce qu'elle ne sait pas encore
- **Social proof** — ce que les autres ont déjà obtenu
- **Urgence** — pourquoi maintenant

---

## Étape 5 — KPIs recommandés

Selon l'objectif, recommander les métriques adaptées :

| Objectif | KPIs recommandés |
|----------|-----------------|
| Awareness | Portée, impressions, taux d'engagement, nouveaux abonnés |
| Leads | Nombre de leads, CPL, taux de conversion landing page |
| Conversion | Ventes, CA généré, ROAS, taux de conversion |
| Rétention | Taux d'ouverture email, réactivation, churn réduit, LTV |
| Notoriété marque | Share of voice, mentions, trafic direct |

Proposer 2-3 KPIs prioritaires avec des cibles chiffrées si possible.

---

## Étape 6 — Recommandation des skills à lancer

Selon l'objectif, les canaux et le scope de la campagne, recommander les prochaines commandes :

| Si... | Lancer |
|-------|--------|
| Campagne complète | `/campaign` |
| Plan seul d'abord | `/plan` |
| Posts réseaux en priorité | `/social` |
| Séquence email prioritaire | `/email` |
| Landing page nécessaire | `/landing` |
| Pub payante prévue | `/adcopy` + `/ad` |
| Audience mal définie | `/icp` avant tout |

---

## Checklist avant livraison
- [ ] Tous les champs du brief sont remplis (pas de [à compléter])
- [ ] Message clé formulé en 1 phrase précise
- [ ] Niveau de conscience de l'audience identifié
- [ ] KPIs chiffrés (ou fourchettes) fournis
- [ ] Contraintes documentées (même si "aucune")
- [ ] Prochaines étapes recommandées avec commandes

---

## Output

`campaigns/YYYY-MM-DD_[slug]/brief.md`

Format :
```markdown
# Brief — [Nom de la campagne]
Date : [YYYY-MM-DD]

---

## Objectif
**Type :** [awareness / leads / conversion / rétention]
**Cible chiffrée :** [X leads / X ventes / X% engagement]
**Deadline :** [date]

## Produit / Offre
**Ce qu'on vend :** [description précise]
**Prix / conditions :** [si applicable]
**USP :** [ce qui différencie cette offre]
**Preuve sociale disponible :** [témoignages, chiffres, labels]

## Audience cible
**Profil :** [qui — rôle, situation, secteur]
**Douleur principale :** [ce qui les frustre aujourd'hui]
**Désir principal :** [ce qu'ils veulent vraiment]
**Niveau de conscience :** [1 à 5 — avec description]

## Message clé
**En une phrase :** [formulation précise]
**Angle dominant :** [bénéfice / douleur / curiosité / social proof / urgence]
**Ton :** [registre — depuis BRAND.md]

## Canaux
**Prioritaires :** [canal 1] · [canal 2]
**Secondaires :** [canal 3 si pertinent]
**Format par canal :**
- [Canal 1] → [format recommandé]
- [Canal 2] → [format recommandé]

## KPIs
| Métrique | Cible | Canal |
|---------|-------|-------|
| [KPI 1] | [valeur] | [canal] |
| [KPI 2] | [valeur] | [canal] |

## Contraintes
**Budget :** [montant ou "non défini"]
**Ressources disponibles :** [visuels, vidéos, témoignages...]
**À éviter :** [ton, formulations, angles interdits]
**Contraintes légales / brand :** [si applicable]

## Contexte
[Infos importantes non catégorisées — concurrents, actualité, événement déclencheur...]

---

## Prochaines étapes recommandées
- [ ] `/campaign` — stack complet
- [ ] `/plan` — plan stratégique seul
- [ ] `/social` — posts réseaux
- [ ] `/email` — séquence email
- [ ] `/landing` — landing page
```
