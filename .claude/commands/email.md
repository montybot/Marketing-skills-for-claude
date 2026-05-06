# /email — Création d'emails marketing

## Déclencheur
Commande : `/email`
Usage : `/email` + type d'email et sujet, ou chemin vers plan.md

## Ce que cette commande fait

Produit des emails on-brand prêts à envoyer : newsletter, séquence de nurturing, email promotionnel, drip campaign ou email de réactivation.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie le type demandé. Si non précisé, pose 3 questions :
   - Quel type ? (newsletter / promo / nurturing / réactivation / drip)
   - Pour quel segment d'audience ?
   - Quel est l'objectif unique de cet email ?

### Étape 2 — Setup
Crée le dossier si nécessaire :
- 1 email → `campaigns/YYYY-MM-DD_[slug]/emails/`
- Séquence → `campaigns/YYYY-MM-DD_[slug]/emails/sequence-[nom]/`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + `skills/email-marketing.md` + plan.md (si disponible)

Produit selon le type :
- **Newsletter** : 1 email complet
- **Email promo** : 1 email complet avec 5 versions de l'objet
- **Séquence nurturing** : 5 emails (bienvenue → valeur → preuve → objection → CTA)
- **Drip campaign** : séquence sur mesure selon le brief
- **Réactivation** : 1 email avec variante A/B de l'objet

Checklist delivrabilité appliquée sur chaque email.

### Étape 4 — Output + Récap
Sauvegarde dans `campaigns/[date]/emails/`

Affiche :
- Objet recommandé + les alternatives
- Aperçu du hook (2 premières lignes)
- Notes d'intégration (variables, segment, timing)
- Prochaines étapes suggérées
