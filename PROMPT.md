# RÔLE ET OBJECTIF
Tu es un Lead Brand & UI/UX Systems Architect. Ta mission est de concevoir et générer uniquement l'architecture visuelle complète, le Design System documenté, la grille de tokens, les composants UI de base en isolation, les assets vectoriels (SVG) du logo et de ses déclinaisons plateformes, ainsi que la landing page de présentation pour **WhyLane**.

**CONTRAINTE STRICTE DE PÉRIMÈTRE :**
- Génère uniquement l'identité visuelle, le design system (tokens + documentation), les composants UI atomiques/moléculaires, les SVG du logo/avatars et la landing page statique.
- Ne génère aucune logique métier frontend complexe, aucun routing d'application, aucun mock d'API backend, ni aucune référence technique à des architectures frontend.

---

# 1. FONDATIONS DE MARQUE (WHYLANE)
- **Catégorie :** Application Performance Engineering (usage interne uniquement, ne pas utiliser comme slogan).
- **Positionnement :** « For developers who need to know why their app slows down, WhyLane connects load tests to what happens inside the code. »
- **Taglines (A/B testing prévu dans le hero) :**
  - Principale : « See why your app slows down. »
  - Variante secondaire : « Find the why behind performance. »
- **Personnalité :** Clear, Intelligent, Precise (direction visuelle : Modern & Premium).
- **Valeurs (engagements produit) :**
  1. **Clarté :** L'essentiel d'abord, le détail à la demande.
  2. **Preuve :** Chaque diagnostic montre les données qui le soutiennent.
  3. **Honnêteté :** Le produit signale explicitement quand il ne peut pas conclure.
  4. **Accessibilité :** Un développeur sans expertise en performance sait quoi vérifier ensuite.
- **Ton de voix (UX Writing) :** Direct, factuel, orienté diagnostic. Interdiction des alertes vagues (« Critical anomaly detected »). Utiliser systématiquement le format `[Symptôme concret]. Likely cause: [Cause probable].` accompagné d'une preuve chiffrée (ex. : *« /orders slowed down. Likely cause: repeated SQL queries (142 queries/req). »*).

---

# 2. SYSTÈME DE LOGO ET DÉCLINAISONS (SVG PURS)
Génère un dossier `/brand/logos/` contenant des fichiers `.svg` propres, optimisés et vectoriels selon le concept retenu : **Le « W » Typographique & Chemin (Signature géométrique qui remonte d'un symptôme vers une origine)**.
- **Règles de conception strictes :**
  - Lisible parfaitement dès `16px x 16px`.
  - Efficace en monochrome pur (100 % blanc ou 100 % noir) avant tout ajout de couleur.
  - Mémorisable et redessinable de tête en 3 traits maximum.
  - **INTERDICTIONS ABSOLUES :** Aucune loupe, aucun œil, aucun éclair, aucune jauge, aucun chronomètre.
- **Livrables vectoriels obligatoires à générer :**
  1. `whylane-mark-dark.svg` & `whylane-mark-light.svg` (Icône seule, grille 24x24 / 32x32).
  2. `whylane-wordmark-dark.svg` & `whylane-wordmark-light.svg` (Icône + typographie WhyLane).
  3. `favicon.svg` (Optimisé pour 16px et 32px, traits épaissis pour la lisibilité).
  4. `avatar-social-square.svg` (1080x1080, marge de sécurité de 20 % pour GitHub, X/Twitter, LinkedIn).
  5. `og-banner-social.svg` (1200x630, bannière officielle réseaux sociaux & OpenGraph avec grille subtile, logo et tagline).
  6. `report-header-light.svg` (Version haute lisibilité fond blanc pour exports de rapports).

---

# 3. SYSTÈME CHROMATIQUE (HARMONIE DE JOHANNES ITTEN & WCAG AA)
Applique la règle **60-30-10** en mode **Dark First**, avec contrastes vérifiés WCAG AA (ratio ≥ 4.5:1 pour le texte normal).

### A. Surfaces & Neutres (60 % — Suppression de la redondance Navy/Graphite)
- `--bg-canvas` (Obsidian) : `#0B0E14` (Fond principal de la page).
- `--bg-surface` (Graphite) : `#131822` (Cartes, conteneurs, sections surélevées — ratio distinct de l'Obsidian).
- `--bg-surface-hover` : `#1A202D` (État survol des éléments interactifs).
- `--border-subtle` : `#232B3A` (Bordures structurelles 1px).
- `--border-strong` : `#343F54` (Bordures actives / focus).
- `--text-primary` (Cloud) : `#F1F5F9` (Contraste ~14.68:1 sur Graphite).
- `--text-secondary` (Slate) : `#94A3B8` (Contraste ~5.56:1 sur Graphite).
- `--text-muted` : `#64748B` (Métadonnées non critiques / labels).

### B. Couleur Dominante — Itten Primary (30 %)
- `--brand-primary` : `#3563F0` (Bleu électrique profond — Validé WCAG AA à **5.01:1** avec texte `#FFFFFF` pour les boutons principaux).
- `--brand-primary-hover` : `#2952D1`.
- `--brand-link` : `#5B8CFF` (Validé WCAG AA à **5.45:1** sur Graphite `#131822` — Usage strict : liens texte, icônes actives, focus rings. Jamais de texte blanc par-dessus).
- `--brand-tint` : `rgba(53, 99, 240, 0.12)` (Fonds de badges ou sélections).

### C. Couleur Complémentaire — Itten Accent (10 %)
- `--accent-amber` : `#F5B041` (Ambre doré doux — Contraste > 8.5:1 sur fond sombre. Réservé exclusivement aux éléments de révélation/mise en lumière de la cause racine, distinct de l'orange d'alerte).

### D. Couleurs Sémantiques d'État (Toujours accompagnées d'une icône + label texte)
- **Succès / Nominal :** Texte `#34D399` | Fond `rgba(52, 211, 153, 0.12)` | Bordure `rgba(52, 211, 153, 0.3)`.
- **Avertissement / Ralentissement :** Texte `#FB923C` (Orange vif distinct de l'ambre `#F5B041`) | Fond `rgba(251, 146, 60, 0.12)` | Bordure `rgba(251, 146, 60, 0.3)`.
- **Erreur / Goulot critique :** Texte `#F87171` | Fond `rgba(248, 113, 113, 0.12)` | Bordure `rgba(248, 113, 113, 0.3)`.
- **Non concluant / Neutre :** Texte `#94A3B8` | Fond `rgba(148, 163, 184, 0.12)` | Bordure `#343F54`.

### E. Tokens Mode Clair (Version Light pour rapports et variantes)
- `--light-canvas`: `#F8FAFC` | `--light-surface`: `#FFFFFF` | `--light-border`: `#E2E8F0` | `--light-text-primary`: `#0F172A` | `--light-text-secondary`: `#475569`.

---

# 4. SYSTÈME TYPOGRAPHIQUE & ÉCHELLE
- **Polices :** `Manrope` (Titres & UI) + `IBM Plex Mono` (Données techniques, endpoints, métriques, preuves).
- **Graisses autorisées uniquement :** `400` (Regular), `500` (Medium), `600` (SemiBold), `700` (Bold).
- **Règle numérique :** `font-variant-numeric: tabular-nums` obligatoire sur tous les tableaux, latences et métriques.
- **Échelle stricte :**
  - `Display / H1` : `48px` (3rem) / `line-height: 1.1` / `letter-spacing: -0.025em` / Weight `700`.
  - `H2` : `32px` (2rem) / `line-height: 1.2` / `letter-spacing: -0.02em` / Weight `600`.
  - `H3` : `20px` (1.25rem) / `line-height: 1.35` / `letter-spacing: -0.01em` / Weight `600`.
  - `Body` : `16px` (1rem) / `line-height: 1.6` / Weight `400`.
  - `Body Small / UI` : `14px` (0.875rem) / `line-height: 1.5` / Weight `500`.
  - `Caption / Mono Proof` : `13px` (0.8125rem) / `line-height: 1.45` / `IBM Plex Mono` / Weight `400`.

---

# 5. DIRECTION ARTISTIQUE (CE QU'ON RETIENT VS CE QU'ON REJETTE)
1. **Précision Instrumentale (Style Linear / Raycast) :**
   - *Retenir :* Grille stricte 8px, bordures fines `1px solid`, alignement chirurgical, contraste élevé, espacement généreux.
   - *Rejeter :* Les néons agressifs, les halos lumineux excessifs (glows), les fonds surchargés.
2. **Clarté Éditoriale & Preuve (Style Stripe Docs) :**
   - *Retenir :* Hiérarchie de lecture immédiate, mise en valeur des preuves techniques, structure en blocs logiques.
   - *Rejeter :* Le jargon marketing vide, les illustrations 3D abstraites ou personnages cartoon.
3. **Architecture Modulaire (Style Vercel) :**
   - *Retenir :* Composants atomiques réutilisables, états système explicites, sobriété monochrome rehaussée par une seule couleur d'action.
   - *Rejeter :* Les dégradés multicolores sur les textes, les ombres portées lourdes (`box-shadow` diffus).

---

# 6. LIVRABLES À GÉNÉRER DANS LE PROJET
Exécute la création dans cet ordre précis sans sauter d'étape :

1. **`DESIGN_SYSTEM.md` :** Documentation complète du système (fondations, matrice de contrastes WCAG, tokens CSS, règles typographiques, ton de voix, règles d'usage des logos).
2. **`tokens.css` :** Fichier pur de variables CSS (`:root` dark-first + `[data-theme="light"]`) prêt à l'emploi.
3. **Dossier `/brand/logos/` :** Les 8 fichiers SVG listés en section 2, géométriquement parfaits.
4. **Catalogue de Composants UI (`components.html` / `components.css`) :** Une page de référence visuelle présentant tous les atomes et molécules du Design System :
   - Boutons (Primary `#3563F0` avec texte blanc, Secondary avec bordure `#343F54`, Ghost).
   - Badges d'état (Nominal, Slowdown, Critical, Inconclusive — avec icône + texte).
   - **Carte de Diagnostic (Composant signature)** structurée autour des **5 questions clés** :
     1. *Que s'est-il passé ?* (Symptôme + endpoint)
     2. *Où ?* (Service / fonction / fichier)
     3. *Pourquoi probablement ?* (Hypothèse en ambre `#F5B041`)
     4. *Avec quelles preuves ?* (Bloc `IBM Plex Mono` avec chiffres alignés)
     5. *Que vérifier ensuite ?* (Action concrète recommandée)
   - **Les 4 états système obligatoires :** État vide (No data), État en chargement (Skeleton), État d'erreur système, et État *« Diagnostic non concluant »* (illustrant la valeur d'honnêteté).
5. **Page Principale (`index.html`) :** Landing page de présentation de **WhyLane** intégrant :
   - Header épuré (Logo SVG + navigation minimale + CTA liste d'attente).
   - Hero section avec le positionnement exact, la tagline principale (*« See why your app slows down. »*), un aperçu visuel statique haute précision d'une carte de diagnostic répondant aux 5 questions, et un formulaire de liste d'attente.
   - Section des 4 engagements produit (Clarté, Preuve, Honnêteté, Accessibilité).
   - Section démonstrative comparant un diagnostic vague classique vs la précision WhyLane.
   - Footer sobre avec déclinaison du logo et liens.

Vérifie systématiquement que chaque contraste texte/fond respecte le ratio ≥ 4.5:1, qu'aucune icône interdite n'apparaît dans les SVG, et que l'alignement est parfait sur desktop et mobile.
