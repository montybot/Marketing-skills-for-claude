# /launch — Plan de lancement produit

## Déclencheur
Commande : `/launch`
Usage : `/launch` + produit à lancer et date cible, ou chemin vers brief.md

## Ce que cette commande fait

Produit un plan de lancement complet J-30 → J+7 : timeline par phase, séquence de communication jour par jour, assets à préparer, checklist opérationnelle et métriques par étape.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Si non précisé, pose 4 questions :
   - Quel produit / service / feature lance-t-on ?
   - Quel est le Jour J (date cible) ?
   - Quels canaux sont disponibles ? (email / LinkedIn / Instagram / ads / PR...)
   - Y a-t-il une offre de lancement ? (early bird / prix spécial / places limitées / aucune)

### Étape 2 — Cadrage
Lit : `brand/BRAND.md` + `skills/launch-plan.md`

Identifier :
- Type de lancement (SaaS / cours / produit / service / événement / feature)
- Audience et niveau de conscience (depuis brief.md ou BRAND.md)
- Message central du lancement (1 phrase)
- Arc : point A → point B (transformation promise)

### Étape 3 — Plan J-30 → J+7

Produit les 6 phases dans l'ordre :

**Phase 1 — Préparation (J-30 à J-22)**
Liste complète des assets à créer + actions techniques

**Phase 2 — Teasing indirect (J-21 à J-15)**
2-3 posts problem-awareness + email waitlist + stories

**Phase 3 — Révélation progressive (J-14 à J-8)**
Planning jour par jour : posts + emails + démo + partenaires

**Phase 4 — Compte à rebours (J-7 à J-1)**
1 action par jour : témoignages / objections / countdown + emails J-7, J-3, J-1

**Phase 5 — Jour J**
Séquence horaire : 08h → 21h avec emails + posts + monitoring

**Phase 6 — Post-lancement (J+1 à J+7)**
Relances + témoignages + bilan semaine 1

### Étape 4 — Checklist pré-lancement
Produit la checklist opérationnelle complète (technique + contenu + opérationnel).

### Étape 5 — Assets et skills recommandés
Pour chaque asset identifié, indiquer le skill à lancer :
`/landing` · `/email` · `/social` · `/thread` · `/carousel` · `/video` · `/adcopy` · `/ad`

### Étape 6 — Output
Crée le dossier : `campaigns/YYYY-MM-DD_launch-[slug]/`
Sauvegarde :
- `campaigns/[date]/launch-plan.md` — plan complet
- `campaigns/[date]/checklist.md` — checklist opérationnelle

Affiche :
- Message central du lancement (1 phrase)
- Arc narratif point A → B
- Vue d'ensemble des 6 phases avec dates calculées depuis le Jour J
- Les 3 actions les plus critiques avant J
- Skills recommandés à lancer en priorité
