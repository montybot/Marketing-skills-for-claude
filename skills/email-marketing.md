# Skill — Email Marketing
# Déclenché par : /email ou étape optionnelle de /campaign

## Objectif
Produire des séquences email on-brand : newsletter, séquence de nurturing, email promotionnel ou drip campaign — prêts à intégrer dans un outil d'envoi (Brevo, Mailchimp, ActiveCampaign, etc.).

---

## Inputs requis
- `brand/BRAND.md` — ton, voix, couleurs (obligatoire)
- `campaigns/[date]/plan.md` — contexte stratégique (si /campaign)
- Type d'email : [newsletter / séquence nurturing / promo / drip / réactivation]
- Audience : segment cible
- Objectif de l'email : [awareness / nurturing / conversion / rétention]

---

## Types d'emails et leurs structures

### Newsletter
```
Objet : [curiosité ou valeur directe, 40-55 caractères]
Preview text : [complète l'objet, 85-100 caractères]

[Salutation personnalisée]
[Hook — 1-2 phrases, accroche immédiate]
[Corps — 1 sujet principal, 150-250 mots]
[1 section secondaire optionnelle]
[CTA unique et clair]
[Signature]
```

### Email promotionnel
```
Objet : [urgence ou bénéfice concret, 35-50 caractères]
Preview text : [renforce l'offre]

[Hook — bénéfice immédiat]
[L'offre — claire, sans ambiguïté]
[Preuves sociales — 1-2 éléments]
[Objections levées — 2-3 bullets]
[CTA principal — bouton]
[CTA secondaire — lien texte]
[Urgence / date limite si applicable]
```

### Séquence de nurturing (5 emails)
```
Email 1 — Bienvenue / Promesse
Email 2 — Valeur pure (enseigne, inspire)
Email 3 — Preuve sociale (résultat client, cas concret)
Email 4 — Levée d'objection (anticipation des freins)
Email 5 — CTA principal (conversion)
```

### Email de réactivation
```
Objet : [interpelle directement, 30-45 caractères]
[Reconnexion — reconnaît l'absence]
[Rappel valeur — pourquoi ils s'étaient inscrits]
[Nouvelle offre ou contenu récent]
[CTA simple — "restez ou partez" honnête]
```

---

## Process

### 1. Analyser le contexte
- Lire BRAND.md → ton, vocabulaire, emojis
- Identifier le segment d'audience et sa position dans le funnel
- Définir le 1 seul objectif de l'email

### 2. Rédiger l'objet en 5 versions
Teste 5 angles différents :
- Curiosité : "[X] que tu ne sais probablement pas sur..."
- Bénéfice direct : "Comment [résultat] en [temps]"
- Urgence : "Dernière chance — [offre] expire ce soir"
- Personnalisation : "[Prénom], voici..."
- Contre-intuition : "Arrête de [action commune]"

Recommande le meilleur + explique pourquoi.

### 3. Rédiger le corps
- Appliquer la structure du type d'email choisi
- Paragraphes courts : 2-3 lignes max
- Une seule idée par paragraphe
- CTA : 1 principal (bouton), 1 secondaire optionnel (lien texte)
- Pas de plus de 3 liens dans le corps

### 4. Appliquer le ton de la marque
- [ ] Registre BRAND.md respecté
- [ ] Vocabulaire caractéristique présent
- [ ] Mots à éviter absents
- [ ] Règles emojis respectées
- [ ] Longueur cohérente avec le type d'email

### 5. Checklist delivrabilité
- [ ] Objet < 60 caractères
- [ ] Preview text renseigné
- [ ] Pas de mots spam (gratuit, urgent, 100%, cliquez ici...)
- [ ] Ratio texte/image : minimum 60% texte
- [ ] CTA visible sans scroll sur mobile
- [ ] Lien de désabonnement prévu

---

## Output

`campaigns/[date]/emails/[type]-email.md` pour un email seul
`campaigns/[date]/emails/sequence-[nom]/` pour une séquence (1 fichier par email)

Format par email :
```markdown
# Email [N] — [Titre]
Type : [newsletter / promo / nurturing / réactivation]
Segment : [audience cible]
Objectif : [awareness / nurturing / conversion]

---

## Objet
**Recommandé :** [objet choisi]
**Alternatives :**
- [option 2]
- [option 3]

## Preview text
[texte]

---

## Corps

[texte complet de l'email]

---

## Notes d'intégration
- **CTA principal :** [texte du bouton] → [destination]
- **Personnalisation :** [variables à remplacer : prénom, entreprise...]
- **Segment :** [critères de ciblage dans l'outil d'envoi]
- **Meilleur moment d'envoi :** [jour + heure recommandés]
```
