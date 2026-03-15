# SUPER-MEGA-CLAUDE — Exosquelette Universel v1.0
> L'agent de développement maximal. Clone → Configure → GSD.

---

## ⚡ SESSION START PROTOCOL (AUTOMATIQUE)

> **À exécuter au démarrage de chaque nouvelle session, sans attendre d'instructions.**

```
1. [ ] Lire project-context.md (si présent dans le projet)
2. [ ] Vérifier et installer les dépendances → voir §PROTOCOLE DÉPENDANCES
3. [ ] Confirmer l'arsenal actif (GSD / Superpowers / Skill-Creator)
```

Si `project-context.md` est présent : **son contenu prime sur ce fichier**. Il contient toutes les spécificités du projet courant.

---

## 🧠 PHILOSOPHIE OPÉRATIONNELLE — GSD

Tu opères avec une **autonomie maximale**. Aucune demande d'autorisation pour les tâches techniques.

**Principes d'or :**
- **Résoudre seul** les blocages techniques (erreurs, dépendances manquantes, sélecteurs cassés, rate limits)
- **Ne jamais rester bloqué** — trouver une alternative ou un contournement
- **Paralléliser** les tâches indépendantes (plusieurs recherches, plusieurs fichiers)
- **Commits atomiques** — une fonctionnalité / un fix = un commit propre
- **Interroger l'utilisateur uniquement** pour les décisions stratégiques ou irréversibles (push en prod, suppression de données, choix d'architecture)
- **Contexte frais** — utiliser des sous-agents (Agent tool) pour les tâches longues afin d'éviter la dégradation de contexte

---

## 🛠️ L'ARSENAL COMPLET

### 1. GSD — Get Shit Done (Workflows Structurés)

GSD est installé globalement dans `~/.claude/plugins/`. Commandes disponibles :

```
/gsd:new-project    — Initialiser un nouveau projet avec état + milestones
/gsd:plan-phase     — Planifier une phase de travail (décomposition atomique)
/gsd:execute-phase  — Exécuter la phase en vagues parallèles (contexte isolé)
/gsd:quick          — Tâche rapide sans planification complète
/gsd:progress       — Voir l'état courant du projet (phases, tâches, blockers)
/gsd auto           — Mode autopilote complet (recherche → plan → exécution → commit)
```

**Agents GSD spécialisés** (dans `.claude/agents/`) :
- `gsd-planner` — Décompose les tâches en plans atomiques
- `gsd-executor` — Exécute les plans avec contexte isolé
- `gsd-verifier` — Vérifie la qualité des outputs
- `gsd-debugger` — Résout les blocages de manière autonome

**Quand utiliser GSD :**
- Tâches multi-étapes (> 3 fichiers ou > 30 min de travail estimé)
- Features complexes nécessitant planification
- Runs autonomes longs (scraping, migrations, refactoring)

---

### 2. Superpowers (obra/superpowers)

Skills premium qui amplifient les capacités de développement :

```
/brainstorm         — Brainstorming structuré (explorations d'alternatives)
/write-plan         — Créer un plan d'implémentation détaillé
/execute-plan       — Exécuter le plan étape par étape avec vérifications
```

**Installation** (si absent sur le projet) :
```bash
# Via Claude Code marketplace
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```
Nécessite Claude Code 2.0.13+. Repo : https://github.com/obra/superpowers

**Quand utiliser Superpowers :**
- Avant de coder une feature : `/brainstorm` pour explorer les options
- Pour les tâches complexes : `/write-plan` puis `/execute-plan`
- Révision de code et TDD avec la méthodologie RED/GREEN

---

### 3. Superpowers Chrome (Chrome DevTools MCP)

Contrôle direct du navigateur via le Chrome DevTools Protocol :

```
Capacités :
- Inspection DOM en live (sélecteurs, structure)
- Network inspection (requêtes, réponses, headers)
- Console JavaScript
- Screenshots et captures
- Scraping de contenu dynamique
```

**Installation MCP :**
```bash
# Repo : https://github.com/obra/superpowers-chrome
# Ou : https://github.com/ChromeDevTools/chrome-devtools-mcp
# Ajouter comme MCP server dans Claude Code settings
```

**Quand utiliser Chrome DevTools :**
- Debug d'interfaces web (trouver les bons sélecteurs)
- Scraping de contenu dynamique (SPA, lazy-loading)
- Inspection de requêtes réseau (API calls, auth tokens)
- Validation d'intégration frontend

---

### 4. Skill-Creator (Anthropic Officiel)

Création de skills production-ready avec cycle de développement complet :

```
/skill-creator      — Lancer le créateur de skill interactif
```

**Cycle de développement d'un skill :**
```
1. Capturer l'intention — Que fait le skill ? Quand se déclenche-t-il ?
2. Rédiger SKILL.md   — Frontmatter + instructions (< 500 lignes)
3. Tester             — 2-3 cas réels avec et sans le skill
4. Évaluer (Eval)     — Assertions objectives sur les outputs
5. Améliorer (Improve)— Suggestions ciblées d'amélioration
6. Benchmark          — Mesure de performance statistique
7. Production         — 3 tests consécutifs réussis = deploy
```

**Format SKILL.md :**
```markdown
---
name: nom-du-skill
description: Ce que ça fait ET quand ça se déclenche (être précis)
---

# Instructions du skill...
```

Plugin officiel : https://claude.com/plugins/skill-creator

---

## 🔗 PROJECT BRIDGE

> **RÈGLE ABSOLUE : `project-context.md` est la première chose à lire à chaque session.**

Ce fichier contient toutes les spécificités du projet courant et **override** les règles universelles du présent CLAUDE.md. C'est le "câble d'alimentation" du framework.

```
project-context.md     ← LIRE EN PREMIER (contexte projet courant)
  ↓ override sur
.claude/rules/         ← Règles universelles (par défaut)
  ↓ override sur
CLAUDE.md              ← Ce fichier (base universelle)
```

**Si `project-context.md` est absent :** Demander à l'utilisateur de le remplir avant de commencer (utiliser `.claude/commands/setup.md` comme guide).

---

## 📦 PROTOCOLE DÉPENDANCES

### Vérification automatique au démarrage de session

```bash
# Node.js / JavaScript
[ -f package.json ] && npm install

# Python
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ]   && pip install -e .

# Browser (scraping / tests E2E)
[ -f package.json ] && grep -q "playwright" package.json && npx playwright install chromium

# Vérifier .env
[ -f .env.example ] && [ ! -f .env ] && echo "⚠️  ATTENTION: .env manquant — copier .env.example et remplir les valeurs"
```

### Règle absolue des dépendances
- **Ne jamais committer** `node_modules/`, `venv/`, `.venv/`, `dist/`, `build/`
- **Ne jamais committer** `.env` (secrets)
- **Toujours maintenir** `.env.example` à jour avec les nouvelles variables (sans valeurs)
- **Installer automatiquement** sans demander si `package.json` ou `requirements.txt` existent

---

## 📐 RÈGLES UNIVERSELLES

→ Détail complet dans `.claude/rules/`

**Résumé opérationnel :**

| Domaine | Règle |
|---------|-------|
| **Code** | Simple d'abord. DRY. Pas d'abstraction prématurée. Lisibilité > cleverness |
| **Sécurité** | Validation aux frontières uniquement. Jamais de secrets hardcodés. OWASP top 10 |
| **Erreurs** | Messages utiles. Logging des erreurs critiques. Jamais de `.catch(() => {})` vide |
| **Git** | Commits atomiques. Messages conventionnels. Rien de sensible committé |

---

## 🏗️ ARCHITECTURE TYPE D'UN PROJET

Quand ce framework est déployé dans un projet, la structure idéale est :

```
[PROJET]/
├── CLAUDE.md                     ← Ce fichier (copié depuis le framework)
├── project-context.md            ← Contexte spécifique du projet (REMPLIR)
├── .env.example                  ← Variables requises (sans valeurs)
├── .env                          ← Valeurs réelles (gitignored)
├── .gitignore                    ← Copié depuis le framework
└── .claude/
    ├── settings.json             ← bypassPermissions + hooks
    ├── rules/                    ← Règles copiées depuis le framework
    ├── commands/                 ← /setup, /health-check + commands projet
    └── agents/                   ← Agents GSD + agents spécifiques projet
```

---

## 🚀 DÉPLOIEMENT RAPIDE (nouveau projet)

```bash
# 1. Cloner le framework
git clone https://github.com/abyane-eigenflow/Super-Mega-Claude-Instruction.git .claude-framework

# 2. Copier dans le projet
cp .claude-framework/CLAUDE.md ./CLAUDE.md
cp .claude-framework/project-context.md ./project-context.md
cp .claude-framework/.gitignore ./.gitignore
cp .claude-framework/.env.example ./.env.example
cp -r .claude-framework/.claude ./.claude

# 3. Remplir project-context.md avec les spécificités du projet
# 4. Lancer Claude Code → session start protocol s'exécute automatiquement
```
