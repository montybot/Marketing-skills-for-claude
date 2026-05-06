# /brief — Brief generator

## Déclencheur
Commande : `/brief`
Usage : `/brief` + idée vague, notes brutes, ou contexte de campagne

## Ce que cette commande fait

Transforme une idée vague en brief marketing complet et structuré — prêt à alimenter `/campaign`, `/plan` ou tout autre skill du stack.

> Ne demande que ce qui est vraiment manquant. Pré-remplit depuis BRAND.md ce qui est déjà connu.

### Étape 1 — Analyse de l'input
Lit : `brand/BRAND.md` + `skills/brief-generator.md`

Identifier ce qui est présent dans l'input :
- Objectif (présent / vague / absent)
- Produit / offre (présent / absent)
- Audience (présent / couverte par BRAND.md / absent)
- Deadline (présent / absent)
- Canaux (présent / depuis BRAND.md / absent)

Pré-remplir depuis BRAND.md : audience, canaux, ton, codes visuels.

### Étape 2 — Questions de clarification
Maximum 7 questions, groupées par bloc thématique.
Ne poser que ce qui est vraiment manquant — jamais re-demander ce que BRAND.md renseigne déjà.

Reformuler chaque réponse vague en formulation précise avant de continuer.

### Étape 3 — Construction du brief
Produit dans l'ordre :
1. Objectif (type + cible chiffrée + deadline)
2. Produit / offre (USP + preuve sociale disponible)
3. Audience (profil + douleur + désir + **niveau de conscience 1-5**)
4. Message clé (1 phrase + angle dominant)
5. Canaux (prioritaires + format recommandé par canal)
6. KPIs (2-3 métriques chiffrées selon l'objectif)
7. Contraintes (budget, ressources, limites)
8. Contexte (tout ce qui n'entre pas dans les cases)

### Étape 4 — Recommandation
Suggère les skills à lancer selon l'objectif et le scope :
- Campagne complète → `/campaign`
- Audience floue → `/icp` d'abord
- Plan seul → `/plan`
- Posts prioritaires → `/social`
- Email prioritaire → `/email`
- Pub payante → `/adcopy` + `/ad`

### Étape 5 — Output
Crée le dossier : `campaigns/YYYY-MM-DD_[slug]/`
Sauvegarde : `campaigns/YYYY-MM-DD_[slug]/brief.md`

Affiche :
- Message clé retenu (1 phrase)
- Niveau de conscience de l'audience
- KPIs retenus
- Commande recommandée pour lancer la suite
