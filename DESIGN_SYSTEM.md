# WhyLane — Design System

**Version 1.0** · Dark first · WCAG AA · Grille 8 px
Dernière révision : 29 novembre 2026

---

## 0. Périmètre

Ce dépôt contient **uniquement** l'identité visuelle et le système de design de WhyLane :

| Livrable | Fichier | Rôle |
|---|---|---|
| Documentation | `DESIGN_SYSTEM.md` | Source de vérité des décisions |
| Tokens | `tokens.css` | Variables CSS, dark first + thème clair |
| Logo & déclinaisons | `brand/logos/*.svg` | 8 fichiers vectoriels |
| Composants | `components.css` + `components.html` | Atomes, molécules, états |
| Landing page | `index.html` + `landing.css` | Page de présentation statique |

Aucune logique métier, aucun routing applicatif, aucun mock d'API. Les formulaires de liste d'attente sont des démonstrations statiques : ils valident l'e-mail et affichent un état de confirmation local, sans requête réseau.

---

## 1. Fondations de marque

### 1.1 Catégorie

**Application Performance Engineering** — mention interne uniquement. Cette expression n'est jamais utilisée comme slogan, accroche ou signature publique.

### 1.2 Positionnement

> For developers who need to know why their app slows down, WhyLane connects load tests to what happens inside the code.

Le positionnement est utilisé **mot pour mot** dans le hero de la landing page. Il ne se paraphrase pas en « observabilité de nouvelle génération » ou autre formule creuse.

### 1.3 Taglines

| Variante | Texte | Statut |
|---|---|---|
| A — principale | **See why your app slows down.** | Par défaut |
| B — secondaire | **Find the why behind performance.** | Test A/B |

Le test A/B est câblé dans le hero (`index.html`) via un contrôle segmenté `A / B` volontairement discret, en mono 13 px. Le changement ne modifie que le texte du `h1` : aucune mesure, aucun appel réseau, aucun cookie.

### 1.4 Personnalité

**Clear · Intelligent · Precise** — direction visuelle *Modern & Premium*.

Ce que cela implique concrètement :

- **Clear** → une idée par écran, une action primaire par vue.
- **Intelligent** → la donnée technique est mise en scène, jamais cachée derrière du jargon marketing.
- **Precise** → chiffres alignés, bordures franches, aucun arrondi décoratif excessif.

### 1.5 Valeurs produit

| Valeur | Engagement | Traduction dans l'interface |
|---|---|---|
| **Clarté** | L'essentiel d'abord, le détail à la demande. | La carte de diagnostic ouvre sur le symptôme et l'endpoint. Les traces, spans et plans de requête restent un niveau en dessous. |
| **Preuve** | Chaque diagnostic montre les données qui le soutiennent. | Chaque affirmation porte un chiffre, une baseline et un `file:line`. Pas de preuve → pas d'affirmation. |
| **Honnêteté** | Le produit signale explicitement quand il ne peut pas conclure. | L'état « Inconclusive » est un état de première classe, avec ce qui a été écarté et l'action suivante. |
| **Accessibilité** | Un développeur sans expertise en performance sait quoi vérifier ensuite. | Chaque diagnostic se termine par **une** action concrète, formulée sans prérequis d'outillage. |

### 1.6 Ton de voix (UX Writing)

**Règle unique, non négociable :**

```
[Symptôme concret]. Likely cause: [Cause probable] ([Preuve chiffrée]).
```

Exemples validés :

- `/orders slowed down. Likely cause: repeated SQL queries (142 queries/req).`
- `Likely cause: connection pool exhaustion. Evidence: 34/34 connections busy at 14:31.`
- `Not enough signal to conclude. 1 of 3 signals collected — re-run with a ≥ 60 s profile.`

**Interdits :**

- Les alertes vagues : « Critical anomaly detected », « Something went wrong », « Please investigate ».
- Les hedges sans preuve : « might », « could potentially », « we suspect ».
- Les métaphores : « votre application est en surchauffe », « le goulot d'étranglement ».
- Le point d'exclamation. Jamais.

**Si la preuve manque**, on n'écrit pas une hypothèse plus faible : on écrit la phrase d'inconclusion, puis ce qui a été écarté et comment obtenir le signal manquant.

---

## 2. Logo system

### 2.1 Concept — « Le W Typographique & Chemin »

Une signature géométrique qui **remonte d'un symptôme vers une origine** :

- Le tracé est **une seule ligne continue** qui descend, remonte, redescend puis s'élève plus haut que son point de départ.
- Le tracé se termine par un **nœud** : le point d'origine, la cause identifiée.
- Deux traits au total (une polyligne + un nœud) : redessinable de tête, lisible à 16 px.

**Interdits absolus, vérifiés dans les 8 SVG :** aucune loupe, aucun œil, aucun éclair, aucune jauge, aucun chronomètre. Aucun de ces motifs n'apparaît, ni dans le logo, ni dans les icônes du système.

### 2.2 Construction

Grille de 24 × 24, coordonnées exactes :

```
Polyligne (stroke 2.3, butt caps, miter joins)
  M 2.65 7.1
  L 7.05 21.2
  L 11.65 10.2
  L 16.25 21.2
  L 19.85 5.9

Nœud (cercle plein)
  cx 20.65 · cy 3.5 · r 1.85

Boîte visuelle : x 1.5 → 22.5 · y 1.65 → 22.35 (centrée sur 12,12)
```

```
        ●  ← origine (nœud)
       ╱
      ╱ ╲
     ╱   ╲
    ╱     ╲
   ╱       ╲
```

Règles de construction :

1. Les deux vallées sont à la même hauteur (`y = 21.2`) : la répétition du symptôme.
2. Le sommet central (`y = 10.2`) reste sous les extrémités : le W reste un W.
3. La dernière jambe est **plus longue** que la première (`y = 5.9` vs `7.1`) : le chemin remonte vers l'origine.
4. Le nœud est dans l'axe de la dernière jambe, détaché du trait : il marque un point, il ne le prolonge pas.
5. Aucun arrondi, aucun glow, aucun dégradé dans le mark.

### 2.3 Fichiers livrés

| Fichier | Format | Usage |
|---|---|---|
| `whylane-mark-dark.svg` | 24 × 24 | Icône sur fond sombre (encre `#F1F5F9`) |
| `whylane-mark-light.svg` | 24 × 24 | Icône sur fond clair (encre `#0B0E14`) |
| `whylane-wordmark-dark.svg` | 170.5 × 36 | Lockup horizontal sur fond sombre |
| `whylane-wordmark-light.svg` | 170.5 × 36 | Lockup horizontal sur fond clair |
| `favicon.svg` | 32 × 32 | Tuile `#0B0E14`, coins 7.5, traits épaissis (2.9) |
| `avatar-social-square.svg` | 1080 × 1080 | GitHub, X/Twitter, LinkedIn — marge de sécurité 20 % |
| `og-banner-social.svg` | 1200 × 630 | OpenGraph, bannières sociales, grille subtile |
| `report-header-light.svg` | 1200 × 160 | En-tête d'export de rapport, fond blanc |

**Typographie des SVG :** le wordmark et les textes des bannières sont **vectorisés en paths** (Manrope SemiBold 600, tracking −0.02 em). Aucun SVG ne dépend d'une police installée : le rendu est identique sur tous les systèmes.

### 2.4 Zone de respiration & tailles minimales

- **Clear space** : 20 % de la hauteur du mark sur les quatre côtés. Rien n'entre dans cette zone (ni texte, ni bordure, ni icône).
- **Taille minimale du mark** : 16 px.
- **Taille minimale du wordmark** : 96 px de large (en dessous, utiliser le mark seul).
- **Avatar** : le contenu reste dans les 60 % centraux (marge de 20 % par côté) pour résister au crop circulaire de LinkedIn et X.

### 2.5 Usages

**Autorisé**

- Mark seul pour les contextes contraints (favicon, avatar, app icon, coin d'écran).
- Wordmark sur fond `#0B0E14` ou `#FFFFFF` uniquement.
- Nœud terminal teinté `#F5B041` **uniquement** lorsqu'il désigne une origine identifiée (ex. : état « cause trouvée » d'un rapport). C'est la seule fantaisie autorisée.

**Interdit**

- Recolorer le mark avec une couleur de marque secondaire ou un dégradé.
- Étirer, incliner, outline, ajouter une ombre portée ou un glow.
- Poser le mark sur un fond de valeur moyenne sans conteneur (contraste insuffisant).
- Recomposer le wordmark avec une autre police, un autre tracking ou une autre casse.
- Associer le mark à une loupe, un œil, un éclair, une jauge ou un chronomètre, même en illustration.

---

## 3. Système chromatique

### 3.1 Principe — Itten, règle 60‑30‑10

L'harmonie repose sur trois familles, dans des proportions strictes :

- **60 % — neutres froids** (Obsidian, Graphite, Slate) : la surface de lecture.
- **30 % — bleu électrique** (`#3563F0`) : l'action, le lien, le focus. Une seule couleur d'action.
- **10 % — ambre doré** (`#F5B041`) : la révélation de la cause racine. Jamais une alerte.

L'ambre et l'orange d'alerte sont deux teintes distinctes et **ne doivent jamais être confondues** :

| Rôle | Token | Valeur | Usage |
|---|---|---|---|
| Cause probable | `--accent-amber` | `#F5B041` | Hypothèse, révélation, « Likely cause » |
| Ralentissement | `--state-slowdown-fg` | `#FB923C` | Badge d'état, delta négatif, alerte de perf |

### 3.2 Tokens — surfaces & neutres (60 %)

| Token | Valeur | Usage |
|---|---|---|
| `--bg-canvas` | `#0B0E14` | Fond de page |
| `--bg-surface` | `#131822` | Cartes, panneaux, zones surélevées |
| `--bg-surface-hover` | `#1A202D` | Survolement des surfaces interactives |
| `--bg-inset` | `#0F131B` | Puits enfoncés, pieds de carte, champs |
| `--border-subtle` | `#232B3A` | Hairlines structurelles 1 px |
| `--border-strong` | `#343F54` | Bordures actives, focus, boutons secondaires |

### 3.3 Tokens — texte

| Token | Valeur | Contraste mesuré (sur `#131822`) | Usage |
|---|---|---|---|
| `--text-primary` | `#F1F5F9` | **16.23:1** | Titres, corps, valeurs |
| `--text-secondary` | `#94A3B8` | **6.93:1** | Labels, descriptions, méta |
| `--text-muted` | `#64748B` | **3.74:1** | Voir règle 3.6 |
| `--text-on-brand` | `#FFFFFF` | **5.01:1** sur `#3563F0` | Texte des boutons primaires |
| `--text-on-accent` | `#0B0E14` | **10.27:1** sur `#F5B041` | Texte sur ambre |

### 3.4 Tokens — marque & accent

| Token | Valeur | Usage |
|---|---|---|
| `--brand-primary` | `#3563F0` | Bouton primaire, élément actif |
| `--brand-primary-hover` | `#2952D1` | Survolement du primaire |
| `--brand-link` | `#5B8CFF` | Liens texte, icônes actives, focus ring |
| `--brand-tint` | `rgba(53,99,240,.12)` | Fonds de badge, sélection, halo de focus |
| `--accent-amber` | `#F5B041` | Cause probable uniquement |
| `--accent-amber-tint` | `rgba(245,176,65,.09)` | Fond du bloc « root cause » |

### 3.5 Tokens — états sémantiques

Chaque état est **toujours** rendu avec une icône **et** un label texte. La couleur seule ne porte jamais l'information.

| État | Texte | Fond | Bordure |
|---|---|---|---|
| Nominal | `#34D399` | `rgba(52,211,153,.12)` | `rgba(52,211,153,.3)` |
| Slowdown | `#FB923C` | `rgba(251,146,60,.12)` | `rgba(251,146,60,.3)` |
| Critical | `#F87171` | `rgba(248,113,113,.12)` | `rgba(248,113,113,.3)` |
| Inconclusive | `#94A3B8` | `rgba(148,163,184,.12)` | `#343F54` |

### 3.6 Matrice de contraste — mesures réelles

Ratios calculés selon WCAG 2.1 (luminance relative), arrondis au centième.

| Avant-plan | Arrière-plan | Ratio | Verdict | Règle d'usage |
|---|---|---|---|---|
| `#F1F5F9` | `#131822` | 16.23:1 | AAA | Texte principal |
| `#F1F5F9` | `#0B0E14` | 17.63:1 | AAA | Texte principal |
| `#94A3B8` | `#131822` | 6.93:1 | AA | Labels, texte secondaire |
| `#94A3B8` | `#0B0E14` | 7.53:1 | AA | Labels sur canvas |
| `#64748B` | `#131822` | 3.74:1 | **Échec AA texte normal** | Décoratif ou ≥ 24 px uniquement |
| `#64748B` | `#0B0E14` | 4.06:1 | Échec AA texte normal | Idem |
| `#FFFFFF` | `#3563F0` | 5.01:1 | AA | Bouton primaire uniquement |
| `#5B8CFF` | `#131822` | 5.62:1 | AA | Liens, icônes actives |
| `#5B8CFF` | `#0B0E14` | 6.11:1 | AA | Liens sur canvas |
| `#F5B041` | `#131822` | 9.45:1 | AAA | Cause probable |
| `#FB923C` | `#131822` | 7.85:1 | AAA | Slowdown |
| `#F87171` | `#131822` | 6.43:1 | AA | Critical |
| `#34D399` | `#131822` | 9.25:1 | AAA | Nominal |
| `#0B0E14` | `#F5B041` | 10.27:1 | AAA | **Seul texte autorisé sur ambre** |
| `#FFFFFF` | `#F5B041` | 1.88:1 | **Interdit** | Contraste insuffisant |
| `#0F172A` | `#FFFFFF` | 17.85:1 | AAA | Thème clair |
| `#475569` | `#F8FAFC` | 7.24:1 | AAA | Thème clair |
| `#2952D1` | `#FFFFFF` | 6.52:1 | AA | Lien / primaire en thème clair |

> **Note d'audit.** Les ratios du brief initial (14.68:1, 5.56:1, 5.45:1) étaient des estimations. Les valeurs ci-dessus sont les mesures effectives sur les hex livrés. Deux écarts ont été traités :
> 1. `--text-muted` ne passe pas AA en texte normal sur Graphite → son usage est restreint (voir ci-dessous).
> 2. Le texte blanc sur ambre échoue (1.88:1) → il est interdit ; on utilise Obsidian (10.27:1).

**Règle `--text-muted` :** réservé aux numéros décoratifs (≥ 24 px), séparateurs et glyphes non informatifs. Pour tout label réel, utiliser `--text-secondary` (6.93:1). Le thème clair remappe `--text-muted` sur `#64748B`, qui passe AA sur `#F8FAFC` (4.55:1).

### 3.7 Thème clair

Activé par `<html data-theme="light">`. Les tokens sémantiques sont remappés : aucun composant n'a besoin d'un override.

| Token | Dark | Light |
|---|---|---|
| `--bg-canvas` | `#0B0E14` | `#F8FAFC` |
| `--bg-surface` | `#131822` | `#FFFFFF` |
| `--border-subtle` | `#232B3A` | `#E2E8F0` |
| `--text-primary` | `#F1F5F9` | `#0F172A` |
| `--text-secondary` | `#94A3B8` | `#475569` |
| `--brand-primary` | `#3563F0` | `#2952D1` |
| `--brand-link` | `#5B8CFF` | `#2952D1` |
| `--accent-amber` | `#F5B041` | `#8A5A00` |

En thème clair, l'ambre devient un brun profond (`#8A5A00`, 5.89:1 sur blanc) : l'ambre clair `#F5B041` serait illisible sur blanc. Le sens est conservé, la teinte est adaptée.

Le thème clair est destiné aux **exports de rapports** et aux variantes imprimables. Le produit reste dark first.

---

## 4. Typographie

### 4.1 Polices

| Rôle | Police | Fallback |
|---|---|---|
| Titres & UI | **Manrope** | `ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif` |
| Données & preuves | **IBM Plex Mono** | `ui-monospace, SFMono-Regular, Menlo, monospace` |

Chargement via Google Fonts (`display=swap`), avec fallback système complet. Graisses autorisées : **400, 500, 600, 700** — aucune autre.

### 4.2 Échelle

| Rôle | Taille | Interligne | Interlettrage | Graisse |
|---|---|---|---|---|
| Display / H1 | `48px` (3rem) | `1.1` | `-0.025em` | 700 |
| H2 | `32px` (2rem) | `1.2` | `-0.02em` | 600 |
| H3 | `20px` (1.25rem) | `1.35` | `-0.01em` | 600 |
| Body | `16px` (1rem) | `1.6` | `0` | 400 |
| Body small / UI | `14px` (.875rem) | `1.5` | `0` | 500 |
| Caption / Mono proof | `13px` (.8125rem) | `1.45` | `0` | 400 |

**Exception responsive documentée :** sous 720 px, le Display passe à `36px / 1.12` et le H2 à `26px / 1.25`. C'est le seul écart à l'échelle, motivé par la lisibilité mobile. Il est implémenté dans `landing.css` et `components.css`, pas dans les tokens.

### 4.3 Chiffres

`font-variant-numeric: tabular-nums` est **obligatoire** sur :

- tous les tableaux de preuves ;
- toutes les latences, métriques et pourcentages ;
- tous les deltas et comparaisons de baseline.

Les valeurs monospacées s'alignent en colonne : `1.24 s`, `3.86 s`, `12.40 s`. Une métrique sans baseline n'est pas une preuve : la comparaison doit être visible.

### 4.4 Règles

- Un seul `h1` par page.
- Les labels de section sont en mono 13 px, uppercase, tracking `0.07em`, couleur `--text-secondary`.
- Les liens sont soulignés au survol uniquement, avec un offset de 3 px.
- Pas d'italique : la police n'est pas chargée en italique, et l'emphase passe par la graisse 600 ou l'ambre.

---

## 5. Espace, forme, mouvement

### 5.1 Grille

Base **8 px**. Le seul demi-pas autorisé est **4 px** (`--space-1`), réservé à l'alignement des icônes et aux micro-espaces internes.

| Token | Valeur | | Token | Valeur |
|---|---|---|---|---|
| `--space-1` | 4 px | | `--space-7` | 40 px |
| `--space-2` | 8 px | | `--space-8` | 48 px |
| `--space-3` | 12 px | | `--space-9` | 64 px |
| `--space-4` | 16 px | | `--space-10` | 80 px |
| `--space-5` | 24 px | | `--space-11` | 96 px |
| `--space-6` | 32 px | | `--space-12` | 128 px |

Espacements de composition : sections `96 px`, en-têtes de section `48 px`, padding de carte `24 px`, gap de grille `16 px`.

### 5.2 Rayons

`4` (badge interne, chip), `6` (bouton small, badge), `8` (bouton, input), `12` (carte, panneau), `16` (bandeau CTA), `999` (pastille).

### 5.3 Bordures & élévation

- Structure : `1px solid var(--border-subtle)`.
- Actif / focus : `1px solid var(--border-strong)`.
- Élévation : `0 1px 2px rgba(0,0,0,.35)` **maximum**. Pas d'ombre diffuse, pas de glow.
- La hiérarchie vient du contraste de surface et des hairlines, pas des ombres.

### 5.4 Mouvement

- Durées : `120ms` (fast), `180ms` (base), `320ms` (slow).
- Courbe : `cubic-bezier(.2,.7,.3,1)`.
- Aucune animation décorative. Le seul mouvement continu est le shimmer du skeleton, désactivé sous `prefers-reduced-motion: reduce`.

---

## 6. Composants

### 6.1 Boutons

| Variante | Fond | Bordure | Texte | Usage |
|---|---|---|---|---|
| Primary | `#3563F0` | — | `#FFFFFF` | Action principale, une par vue |
| Secondary | transparent | `#343F54` | `#F1F5F9` | Action secondaire |
| Ghost | transparent | — | `#94A3B8` | Toolbars, lignes denses |
| Disabled | — | — | opacité `.45` | `pointer-events: none` |

Hauteurs : `32` (sm), `40` (défaut), `48` (lg). Rayon `8` (`6` en sm). Focus : ring 2 px `#5B8CFF`, offset 2 px.

### 6.2 Badges d'état

Quatre badges, toujours icône + label :

| Badge | Icône | Sens |
|---|---|---|
| Nominal | cercle + check | Aucun écart détecté |
| Slowdown | courbe descendante | Ralentissement mesuré |
| Critical | triangle + `!` | Goulot critique |
| Inconclusive | cercle + tiret | Signal insuffisant |

Hauteur 26 px, mono 13 px uppercase, rayon 6, fond teinté 12 %, bordure 30 %.

### 6.3 Champs

- Hauteur 44 px, rayon 8, fond `--bg-inset`, bordure `--border-strong`.
- Placeholder en `--text-secondary` (jamais en muted : contraste insuffisant).
- Focus : bordure `--brand-link` + ring global 2 px.
- Erreur : bordure `--state-critical-fg` **et** message écrit sous le champ. Jamais la couleur seule.

### 6.4 Carte de diagnostic — composant signature

C'est le produit. Elle répond aux **cinq questions**, dans cet ordre fixe :

```
┌──────────────────────────────────────────────────────────────┐
│ [Slowdown]  /orders  POST                        2 min ago   │
├──────────────────────────────────────────────────────────────┤
│ 01  WHAT HAPPENED                                            │
│     /orders slowed down                                      │
│     p95 1.24 s → 3.86 s (+211%) · 30 min window              │
├──────────────────────────────────────────────────────────────┤
│ 02  WHERE                                                    │
│     checkout-api › buildOrderSummary()                       │
│     src/orders/summary.ts:88                                 │
├──────────────────────────────────────────────────────────────┤
│ 03  WHY, PROBABLY                                            │
│     ┌────────────────────────────────────────────────────┐   │
│     │ ▪ ROOT CAUSE HYPOTHESIS                            │   │
│     │ Likely cause: repeated SQL queries inside the      │   │
│     │ line-item loop — one query per item instead of a   │   │
│     │ batched lookup.                                    │   │
│     └────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────┤
│ 04  WITH WHAT EVIDENCE                                       │
│     SIGNAL                 VALUE          VS BASELINE        │
│     Queries / request        142                +128         │
│     Time in Postgres         82%              +37 pts        │
│     Rows scanned / request  41,208              ×6.2         │
│     Baseline: 14 queries/req · p95 1.24 s · previous 24 h    │
├──────────────────────────────────────────────────────────────┤
│ 05  WHAT TO CHECK NEXT                                       │
│     → Batch line-item lookups into one query, then re-run    │
│       the /orders profile.                                   │
│       If confirmed: queries/req → 15 · p95 → ~1.3 s          │
├──────────────────────────────────────────────────────────────┤
│ trace 8f2c·a1d4                    Confidence: high · 3 sig. │
└──────────────────────────────────────────────────────────────┘
```

| Question | Contenu | Règle |
|---|---|---|
| 01 · What happened | Symptôme + endpoint + delta | Toujours un chiffre et une fenêtre temporelle |
| 02 · Where | Service › fonction, puis `file:line` | Le fichier est un chip mono, ouvrable dans l'éditeur |
| 03 · Why, probably | Une hypothèse, en ambre | Le mot « probably » est dans le label : c'est une hypothèse |
| 04 · With what evidence | Tableau mono + baseline explicite | `tabular-nums`, deltas alignés à droite |
| 05 · What to check next | Une action concrète + résultat attendu | « If confirmed: … » relie l'action à la preuve |

**L'ambre n'apparaît qu'à l'étape 03.** Nulle part ailleurs dans la carte. C'est la règle qui rend la révélation lisible.

### 6.5 Les quatre états système

| État | Composant | Contenu obligatoire |
|---|---|---|
| **Empty / no data** | `.state` | Titre, explication, action pour élargir la fenêtre |
| **Loading** | `.skeleton` | Barres 10 px, pill d'en-tête, shimmer désactivable |
| **System error** | `.state--error` | Cause technique en mono (`502 · collector unreachable`), réassurance, retry |
| **Inconclusive** | `.state--inconclusive` | Badge, « Not enough signal to name a cause », ce qui a été écarté, action (profil ≥ 60 s) |

L'état **Inconclusive** est le plus important : il matérialise la valeur d'honnêteté. Il n'est jamais masqué, jamais remplacé par une hypothèse faible.

---

## 7. Accessibilité

- **Contraste** : tout texte normal ≥ 4.5:1, texte large ≥ 3:1. Matrice complète en §3.6.
- **Couleur + forme** : chaque état porte une icône et un label. Test en niveaux de gris systématique.
- **Focus** : ring 2 px `#5B8CFF`, offset 2 px, sur tous les éléments interactifs. `:focus-visible` uniquement.
- **Clavier** : skip link en début de page, ordre de tabulation = ordre visuel, aucun piège de focus.
- **Cibles** : 40 px minimum pour les boutons, 44 px pour les champs.
- **Mouvement** : `prefers-reduced-motion` coupe le shimmer et le smooth scroll.
- **Sémantique** : `header` / `nav` / `main` / `section` / `footer`, un `h1` par page, titres de sections en `h2`, `aria-label` sur les groupes de contrôles.
- **Formulaires** : labels visibles ou `sr-only`, `autocomplete="email"`, validation native + message écrit.
- **Langue** : `lang="en"` sur les pages produit (la copy est anglaise).

---

## 8. Implémentation

### 8.1 Ordre de chargement

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
<link rel="stylesheet" href="landing.css"> <!-- landing uniquement -->
```

`tokens.css` ne contient **que** des custom properties. `components.css` contient le reset, les primitives de layout, la typographie et les composants. `landing.css` ne contient que la composition de la page d'accueil.

### 8.2 Conventions

- Aucun hex en dur dans les composants : toujours `var(--token)`.
- Les variantes suivent `block--variant` (`.btn--primary`, `.badge--slowdown`).
- Les états suivent `is-*` (`.is-delta`) ou un modificateur explicite.
- Les tailles de police passent par les tokens d'échelle ; les exceptions responsive sont documentées en §4.2.
- Le thème clair s'active par `data-theme="light"` sur `<html>` ; il ne se duplique jamais dans les composants.

### 8.3 Vérifications avant livraison

1. Aucun hex hors `tokens.css` (sauf swatches de la page de référence).
2. Chaque couple texte/fond présent dans la matrice §3.6.
3. Aucune icône interdite (loupe, œil, éclair, jauge, chronomètre) dans les SVG.
4. `tabular-nums` sur toutes les métriques.
5. Rendu à 360 px, 768 px, 1440 px.
6. Navigation clavier complète, focus visible.
7. `prefers-reduced-motion` respecté.
8. Les 8 SVG s'ouvrent sans police externe et restent lisibles à 16 px.

---

## 9. Gouvernance

- **Version** : 1.0 — périmètre identité + design system + landing.
- **Propriétaire** : Brand & UI Systems.
- **Prochaine étape** : kit Figma aligné sur les tokens, puis composants produit (tableaux de traces, plans de requête) en respectant §6.4 et §6.5.
- **Règle de changement** : toute nouvelle couleur, taille ou composant doit être ajouté aux tokens **et** documenté ici avant d'entrer dans une page. Pas de one-off.
