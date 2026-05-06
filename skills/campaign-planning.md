# Skill — Campaign Planning
# Déclenché par : /plan ou étape 1 de /campaign

## Objectif
Produire un plan de campagne stratégique complet + slide deck prêt à partager, basé sur le brief et le design system de la marque.

---

## Inputs requis
- `campaigns/[date]/brief.md` — le brief complet
- `brand/BRAND.md` — design system (obligatoire)
- Contexte marché (via web search si disponible)

---

## Process

### 1. Research marché
Utilise **Perplexity MCP en priorité** (outil `perplexity_search`), sinon web search natif.

Effectue 3-4 requêtes ciblées :
1. `"tendances [secteur] [année] audience [cible]"` — contexte marché actuel
2. `"meilleur contenu [canal] [secteur] format engagement"` — angles qui performent
3. `"concurrents [secteur] positionnement messages"` — lacunes à exploiter
4. `"stats études [problème audience] [année]"` — data pour renforcer le message

Documente pour chaque source : insight clé + implication pour la campagne.
Si aucune recherche possible → signale-le et continue avec les infos du brief.

### 2. Construction du plan stratégique

**Persona**
- Nom + profil démographique
- Douleurs principales (3)
- Désirs principaux (3)
- Objections typiques (2-3)
- Où ils passent du temps en ligne

**Funnel de la campagne**
```
AWARENESS → CONSIDERATION → CONVERSION
[contenu] → [contenu]      → [contenu + CTA]
```

**Message principal et variantes**
- Message clé central
- Angle 1 : [rationnel / data-driven]
- Angle 2 : [émotionnel / storytelling]
- Angle 3 : [social proof / résultats]

**Plan de contenu par canal**
| Canal | Format | Fréquence | Objectif |
|-------|--------|-----------|----------|

**KPIs et métriques de succès**
- KPI principal
- KPIs secondaires
- Méthode de tracking

**Roadmap sur 4 semaines**
| Semaine | Focus | Contenus à produire |
|---------|-------|---------------------|

### 3. Slide deck (structure)

Produit les slides en markdown, chaque slide = 1 section :

```
Slide 1 — Titre de campagne + baseline
Slide 2 — Contexte marché (data clé)
Slide 3 — Persona (profil, douleurs, désirs)
Slide 4 — Notre message (core + angles)
Slide 5 — Funnel de campagne
Slide 6 — Plan de contenu par canal
Slide 7 — Roadmap 4 semaines
Slide 8 — KPIs et tracking
Slide 9 — Prochaines étapes
```

---

## Output

Fichiers à créer :
- `campaigns/[date]/plan.md` — plan stratégique complet
- `campaigns/[date]/deck.md` — contenu des slides

Résumé affiché :
- 3 insights marché clés
- Message central retenu
- Nombre de contenus prévus
- Prochaine étape → /social
