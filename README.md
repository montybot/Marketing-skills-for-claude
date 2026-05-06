# 🚀 Marketing Skill Stack

Stack marketing complet dans Claude Code. Un brief → tous les assets.

## Installation

1. Copie ce dossier dans ton projet Claude Code
2. Lance `/brand` avec ton URL ou screenshot de landing page
3. Lance `/campaign` avec ton brief

## Commandes

| Commande | Usage |
|----------|-------|
| `/brand` | Extraire le design system (à faire en 1er) |
| `/campaign` | Stack complet depuis un brief |
| `/plan` | Plan stratégique seul |
| `/social` | Posts réseaux sociaux |
| `/thread` | Thread X (8-15 tweets, hook x3, variante courte) |
| `/email` | Emails marketing (newsletter, séquence, promo, réactivation) |
| `/landing` | Landing page copy + HTML optionnel |
| `/ad` | Brief créatif visuel Meta Ads + Google Display |
| `/adcopy` | Variantes de textes pub Google Ads + Meta Ads |
| `/infographic` | Structure + données + hiérarchie visuelle |
| `/carousel` | Carrousel visuel |
| `/podcast` | Script + questions + talking points + show notes |
| `/icp` | Fiche Ideal Customer Profile depuis données marché |
| `/repurpose` | 1 contenu long → 10 formats courts + matrice de publication |
| `/brief` | Idée vague → brief structuré prêt à lancer |
| `/launch` | Plan de lancement produit J-30 → J+7 + checklist |
| `/video` | Script + storyboard vidéo |

## Intégrations MCP

### Canva (carrousels et infographies)

Canva MCP est natif dans Claude Code — aucun package à installer.

**Activation :**
1. Ouvre Claude Code → Paramètres → MCP
2. Active le MCP **Canva** (connexion OAuth avec ton compte Canva)
3. C'est tout — les commandes `/carousel` et `/infographic` l'utilisent automatiquement

**Ce que ça change :**
- `/carousel` et `/infographic` génèrent le design directement dans Canva
- Un widget d'approbation s'affiche avant la génération (tu valides le plan)
- Le fichier exporté (PNG/PDF) est téléchargé dans `campaigns/[date]/carousel/`
- Le brief markdown est **toujours** sauvegardé en parallèle, même si Canva est utilisé

**Sans Canva MCP :** les commandes produisent un brief markdown complet prêt à utiliser dans Canva manuellement ou à transmettre à un designer.

---

### Perplexity (research marché automatique)

**Activation :**
1. Obtiens une clé API sur [perplexity.ai](https://www.perplexity.ai/settings/api)
2. Ouvre `.claude/settings.json` à la racine du projet
3. Remplace `VOTRE_CLE_API_PERPLEXITY` par ta clé :

```json
{
  "mcpServers": {
    "perplexity": {
      "command": "npx",
      "args": ["-y", "mcp-server-perplexity"],
      "env": {
        "PERPLEXITY_API_KEY": "pplx-xxxxxxxxxxxx"
      }
    }
  }
}
```

**Ce que ça change :** les commandes `/campaign`, `/plan` et `/icp` lancent automatiquement des recherches marché réelles (tendances, concurrents, stats secteur) au lieu de se baser uniquement sur le contexte fourni.

**Sans Perplexity :** fallback sur le web search natif de Claude Code.

---

## Fichiers clés

- `CLAUDE.md` — Règles d'orchestration et routing (cerveau du système)
- `brand/BRAND.md` — Design system extrait (à générer via /brand)
- `skills/` — Instructions de chaque skill
- `campaigns/` — Outputs par campagne
- `.claude/commands/` — Définitions des slash commands

## Prochaines étapes suggérées

- [ ] Lancer `/brand` sur ta landing page
- [ ] Déposer 3-5 posts best-performers dans `brand/references/`
- [ ] Tester `/campaign` avec un vrai brief
- [ ] Connecter Perplexity MCP pour la research automatique
- [ ] Connecter Notion MCP pour la sync hebdomadaire des skills
