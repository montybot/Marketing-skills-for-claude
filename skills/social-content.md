# Skill — Social Content
# Déclenché par : /social ou étape 2 de /campaign

## Objectif
Produire 5 posts réseaux sociaux on-brand, basés sur le plan de campagne et les références performers de la marque.

---

## Inputs requis
- `brand/BRAND.md` — obligatoire (ton, voix, couleurs)
- `brand/references/` — posts best-performers (si disponibles)
- `campaigns/[date]/plan.md` — contexte stratégique
- Brief ou sujet direct (si utilisé en standalone)

---

## Process

### 1. Analyser les références
Si `brand/references/` contient des posts → identifie :
- Format dominant (liste / story / hook-punch / data)
- Longueur moyenne
- Structure du hook
- Type de CTA

### 2. Générer 5 posts (angles différents)

**Post 1 — Hook data/stat**
Structure : Stat surprenante → implication → solution → CTA

**Post 2 — Storytelling**
Structure : Situation → Problème → Turning point → Résultat → Leçon

**Post 3 — Liste de valeur**
Structure : Promesse → N points actionnables → CTA fort

**Post 4 — Contre-intuition**
Structure : Croyance commune → "En réalité..." → Explication → CTA

**Post 5 — Social proof / résultat**
Structure : Résultat concret → Comment → Ce que ça change → CTA

### 3. Adapter par canal

Pour chaque post, produit 2 versions :
- **LinkedIn** : 1200-1800 caractères, espacé, pas d'emojis excessifs
- **Instagram/Twitter** : 150-300 caractères, 3-5 hashtags, ton plus direct

### 4. Appliquer le ton de la marque
Vérifie dans BRAND.md :
- [ ] Registre respecté
- [ ] Mots caractéristiques utilisés
- [ ] Mots à éviter absents
- [ ] Règles emojis respectées

---

## Output

`campaigns/[date]/posts.md` avec :
```markdown
# Posts — [Nom campagne]

## Post 1 — [Angle]
### LinkedIn
[texte complet]

### Instagram
[texte court + hashtags]

---
## Post 2 — [Angle]
...
```

Résumé affiché :
- 5 posts générés
- Angles utilisés
- Meilleur post suggéré pour le carrousel → /carousel
