# /icp — Fiche ICP détaillée

## Déclencheur
Commande : `/icp`
Usage : `/icp` + produit/service et audience cible, ou secteur

## Ce que cette commande fait

Produit une fiche Ideal Customer Profile complète depuis des données marché réelles — démographie, psychographie, jobs-to-be-done, pain points, comportement d'achat, vocabulaire exact — pour calibrer tous les assets créatifs et commerciaux.

### Étape 1 — Validation
Si non précisé, pose 3 questions :
- Quel produit / service à positionner ?
- Quel secteur ou marché cible ? (B2B / B2C, industrie)
- Des données clients existantes à intégrer ? (verbatims, retours terrain, CRM)

### Étape 2 — Research marché
Utilise Perplexity MCP en priorité (outil `perplexity_search`), sinon web search natif.

4-6 requêtes ciblées :
- Statistiques démographiques de l'audience cible
- Pain points et challenges documentés (surveys, études sectorielles)
- Déclencheurs et critères d'achat dans ce marché
- Reviews clients des solutions concurrentes (G2, Capterra, Reddit, Trustpilot)

### Étape 3 — Construction de la fiche
Lit : `skills/icp-research.md`

Produit dans l'ordre :
1. Profil démographique (âge, rôle, structure, budget)
2. Contexte et triggers situationnels
3. Psychographie (valeurs, peurs, aspirations)
4. Jobs-to-be-done (fonctionnel / émotionnel / social)
5. Pain points classés fréquence × intensité avec verbatims
6. Desired outcomes et métriques de succès
7. Comportement d'achat (sources, critères, cycle, blocages)
8. Canaux et influences
9. Objections avec contre-arguments
10. Vocabulaire (mots à utiliser / éviter / formulations qui performent)
11. ICP Card — résumé actionnable 1 page

### Étape 4 — Output
Sauvegarde dans `brand/icp-[slug].md` (asset marque réutilisé entre campagnes).

Affiche :
- ICP Card (résumé 1 page)
- Les 3 pain points principaux
- Le déclencheur d'achat principal
- Les 2 canaux prioritaires
- 3 mots-clés de vocabulaire à intégrer dans le copy
