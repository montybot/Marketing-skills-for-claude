# /thread — Création d'un thread X

## Déclencheur
Commande : `/thread`
Usage : `/thread` + sujet, post source, ou chemin vers plan.md

## Ce que cette commande fait

Produit un thread X complet (8-15 tweets) avec hook testé en 3 versions, développement structuré et dernier tweet CTA — chaque tweet vérifié à 280 caractères.

### Étape 1 — Validation
1. Vérifie que `brand/BRAND.md` est rempli → sinon : "Lance d'abord `/brand`"
2. Identifie le format. Si non précisé, demande :
   - Quel sujet / message principal ?
   - Quel objectif ? (engagement / notoriété / trafic / leads)
   - Format préféré ? (how-to / story / liste / analyse / contre-intuition)
   - Longueur ? (court 5-8 tweets / standard 10-12 / long 13-15)

### Étape 2 — Setup
Si pas de dossier campagne existant :
- Crée `campaigns/YYYY-MM-DD_[slug]/threads/`

### Étape 3 — Exécution
Lit : `brand/BRAND.md` + source (plan/post/sujet) + `skills/thread-x.md`

Produit dans l'ordre :
1. **3 versions du hook** (tweet 1) — stat / question / promesse — avec comptage des caractères
2. **Thread complet** avec le hook recommandé — 1 idée par tweet
3. **Suggestion médias** pour les tweets qui le justifient
4. **Variante courte** (5 tweets) pour les jours de moindre engagement
5. **Tweet 1 isolé** utilisable en post simple si le thread ne décolle pas

Vérification automatique : chaque tweet ≤ 280 caractères (compté précisément).

### Étape 4 — Output
Sauvegarde : `campaigns/[date]/threads/thread-[sujet].md`

Affiche :
- Les 3 versions du hook avec recommandation
- Aperçu des 3 premiers tweets
- Nombre de tweets total
- Prochaines étapes suggérées (→ `/carousel` pour transformer le thread en carrousel)
