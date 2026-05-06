# 🎯 Marketing Skill Stack — Orchestration Rules

## Vue d'ensemble

Ce projet est un stack marketing automatisé. Un brief en entrée → recherche, planning, contenu, visuels et vidéo en sortie.

**Stack complet :**
```
brief.md
  └── /campaign  →  research → plan deck → social posts → carousels → video
  └── /social    →  social posts uniquement
  └── /thread    →  thread X (8-15 tweets)
  └── /email     →  emails marketing (newsletter, séquence, promo, réactivation)
  └── /landing   →  landing page copy + HTML optionnel
  └── /ad        →  brief créatif Meta Ads + Google Display (visuel)
  └── /adcopy    →  variantes de textes pub Google Ads + Meta Ads
  └── /infographic → structure + données + hiérarchie visuelle
  └── /carousel  →  carousel design uniquement
  └── /podcast  →  script + questions + talking points
  └── /icp      →  fiche Ideal Customer Profile depuis données marché
  └── /repurpose →  1 contenu long → 10 formats courts + matrice de publication
  └── /brief     →  idée vague → brief structuré prêt à lancer
  └── /launch    →  plan de lancement produit J-30 → J+7
  └── /plan      →  campaign plan + deck uniquement
  └── /brand     →  extraction du design system
```

---

## 📁 Structure du projet

```
marketing-stack/
├── CLAUDE.md                  ← tu es ici (orchestration + routing)
├── brand/
│   ├── BRAND.md               ← design system extrait (couleurs, typo, composants)
│   └── references/            ← posts best-performers, screenshots, exemples
├── skills/
│   ├── campaign-planning.md   ← skill : plan stratégique + deck
│   ├── social-content.md      ← skill : posts réseaux sociaux
│   ├── carousel-video.md      ← skill : carrousels visuels + script vidéo
│   └── brand-extraction.md    ← skill : extraction du design system
├── campaigns/
│   └── YYYY-MM-DD_[nom]/      ← dossier daté par campagne
│       ├── brief.md
│       ├── plan.md
│       ├── posts.md
│       ├── carousel/
│       └── video/
└── outputs/                   ← assets finaux prêts à publier
```

---

## ⚡ Slash Commands disponibles

| Commande | Déclencheur | Ce qu'elle fait |
|----------|-------------|-----------------|
| `/campaign` | Brief complet | Lance le stack entier en séquence |
| `/plan` | Brief | Plan stratégique + slide deck |
| `/social` | Brief ou plan | 5 posts réseaux sociaux |
| `/thread` | Sujet ou plan | Thread X (8-15 tweets, hook x3, variante courte) |
| `/email` | Brief ou plan | Emails marketing (newsletter, séquence, promo...) |
| `/landing` | Brief ou plan | Landing page copy + HTML optionnel |
| `/ad` | Brief ou plan | Brief créatif visuel Meta Ads + Google Display |
| `/adcopy` | Brief ou plan | Variantes de textes pub Google Ads + Meta Ads |
| `/infographic` | Sujet + données | Structure + hiérarchie visuelle + brief designer |
| `/carousel` | Sujet ou post | Carrousel visuel 5-7 slides |
| `/podcast` | Sujet + invité + durée | Script + questions + talking points + show notes |
| `/icp` | Produit + secteur | Fiche Ideal Customer Profile depuis données marché |
| `/repurpose` | Contenu source | 1 contenu long → 10 formats courts + matrice de publication |
| `/brief` | Idée ou notes brutes | Idée vague → brief structuré prêt à lancer |
| `/launch` | Produit + date J | Plan de lancement J-30 → J+7 + checklist |
| `/video` | Sujet ou post | Script + storyboard vidéo |
| `/brand` | URL ou screenshot | Extrait le design system |

---

## 🧠 Règles de routage

### Règle 1 — Complexité → Sous-agents en parallèle
Si la tâche implique **3 outputs ou plus**, utilise des sous-agents parallèles :
```
/campaign → lance simultanément :
  [agent-1] research + plan
  [agent-2] social content (dès que plan disponible)
  [agent-3] carousel + video (dès que posts disponibles)
```

### Règle 2 — Tâche unique → Skill direct
Si la tâche implique **1 output**, appelle le skill directement sans sous-agent :
```
/social   → skills/social-content.md
/thread   → skills/thread-x.md
/email    → skills/email-marketing.md
/landing  → skills/landing-page.md
/ad          → skills/ad-creatives.md
/adcopy      → skills/ad-copy.md
/infographic → skills/infographic.md
/plan        → skills/campaign-planning.md
/carousel → skills/carousel-video.md
/podcast  → skills/podcast-script.md
/icp       → skills/icp-research.md
/repurpose → skills/repurposing-engine.md
/brief     → skills/brief-generator.md
/launch    → skills/launch-plan.md
/video     → skills/carousel-video.md
```

### Règle 3 — Ordre de séquence obligatoire pour /campaign
```
1. Lire le brief (campaigns/[date]/brief.md)
2. Lire BRAND.md (contexte marque obligatoire)
3. Research marché → Perplexity MCP en priorité, sinon web search natif
4. → Plan stratégique (skills/campaign-planning.md)
5. → Posts sociaux basés sur le plan (skills/social-content.md)
6. → Carrousel basé sur le meilleur post (skills/carousel-design.md)
7. → Script vidéo basé sur le plan (skills/video-script.md)
8. Sauvegarder tous les outputs dans campaigns/[date]/
```

### Règle 4 — Toujours charger BRAND.md en premier
**Avant tout output créatif**, lis `brand/BRAND.md`.
Si le fichier n'existe pas → demande à l'utilisateur de lancer `/brand` d'abord.

### Règle 5 — Nommage des dossiers campagne
Format : `YYYY-MM-DD_[slug-du-brief]`
Exemple : `2026-04-28_lancement-produit-x`

---

## 📋 Format du brief attendu

Quand l'utilisateur lance `/campaign` ou `/plan`, attends un brief avec :

```markdown
# Brief — [Nom de la campagne]

**Objectif :** [awareness / leads / conversion / rétention]
**Produit/service :** [ce qu'on vend]
**Audience cible :** [qui, douleurs, désirs]
**Message clé :** [une phrase]
**Canaux :** [LinkedIn / Instagram / TikTok / Email / ...]
**Deadline :** [date]
**KPIs :** [métriques de succès]
**Contexte :** [infos supplémentaires, contraintes, ton]
```

Si le brief est incomplet → pose les questions manquantes avant de démarrer.

---

## 🎨 Contraintes créatives (toujours appliquées)

- Ton et voix : lire `brand/BRAND.md` → section "Voice & Tone"
- Couleurs : utiliser uniquement la palette définie dans BRAND.md
- Structure des posts : lire `brand/references/` pour les formats qui performent
- Longueur LinkedIn : 1200-1800 caractères, hook sur la 1ère ligne
- Longueur Instagram : 150-300 caractères + 3-5 hashtags
- Carrousels : 5-7 slides, slide 1 = hook fort, dernière slide = CTA

---

## 🔌 Intégrations MCP

### Canva (création de carrousels)
Connecté via le MCP natif Canva (`mcp__claude_ai_Canva__*`).
Aucune configuration supplémentaire requise — s'active automatiquement si le MCP Canva est connecté.

Workflow lors de `/carousel` :
```
list-brand-kits
  → request-outline-review  (widget d'approbation — attendre OK utilisateur)
  → generate-design-structured  (génère la présentation Canva)
  → export-design (PNG pour réseaux / PDF pour print)
```

Styles disponibles : `minimalist` · `playful` · `organic` · `modular` · `elegant` · `digital` · `geometric`
Le style est choisi automatiquement selon le ton de `brand/BRAND.md`.

Si Canva MCP non disponible → fallback brief markdown dans `campaigns/[date]/carousel/carousel.md`.

---

### Perplexity (recherche marché)
Configuré dans `.claude/settings.json`.
Remplace `VOTRE_CLE_API_PERPLEXITY` par ta clé API Perplexity.

Utilisé automatiquement lors de :
- `/campaign` — étape research (step 3)
- `/plan` — contexte marché
- `/icp` — research démographique et comportementale

Requêtes types envoyées à Perplexity :
- Tendances secteur + audience cible
- Angles de contenu qui performent sur [canal]
- Positionnement concurrents + lacunes à exploiter
- Stats et études récentes sur le sujet

Si Perplexity non disponible (clé absente ou erreur) → fallback sur web search natif.

### Notion (sync hebdomadaire — à connecter)
À activer quand Notion MCP sera configuré.
Chaque lundi à 9h :
1. Scanner `skills/` pour les fichiers modifiés
2. Uploader vers la Notion Skills Library
3. Logger dans `outputs/sync-log.md`

---

## ✅ Checklist avant chaque output

Avant de produire un asset, vérifie :
- [ ] BRAND.md chargé ?
- [ ] Brief complet ?
- [ ] Skill file correspondant lu ?
- [ ] Dossier campagne créé au bon format ?
- [ ] Outputs sauvegardés dans le bon dossier ?

---

## 🚀 Démarrage rapide

**1ère fois :**
```
/brand → fournis ton URL ou screenshot de landing page
```

**Ensuite pour chaque campagne :**
```
/campaign → fournis ton brief
```

**Pour un asset seul :**
```
/social "lancement de notre nouveau produit X pour les freelances"
```
