# Super-Mega-Claude — Exosquelette Universel

> Clone ce repo dans n'importe quel projet → Claude devient instantanément un agent surpuissant, autonome, avec son arsenal complet.

---

## Quickstart (3 étapes)

```bash
# 1. Cloner dans un nouveau projet
git clone https://github.com/abyane-eigenflow/Super-Mega-Claude-Instruction.git .claude-framework

# 2. Copier le framework dans le projet
cp .claude-framework/CLAUDE.md ./CLAUDE.md
cp .claude-framework/project-context.md ./project-context.md
cp -r .claude-framework/.claude ./.claude
# Optionnel (ne pas écraser si déjà existant) :
# cp .claude-framework/.gitignore ./.gitignore
# cp .claude-framework/.env.example ./.env.example

# 3. Remplir project-context.md
# Remplacer tous les [placeholders] avec les spécificités du projet

# 4. Lancer Claude Code → initialisation automatique au démarrage
claude
```

---

## Ce qui est inclus

```
CLAUDE.md                  ← Le cerveau universel (GSD + Arsenal complet)
project-context.md         ← Template Project Bridge (à remplir par projet)
.env.example               ← Template variables d'environnement
.gitignore                 ← Gitignore universel (node_modules, .env, venv...)
.claude/
  settings.json            ← bypassPermissions + auto-install deps au démarrage
  rules/
    01-code-quality.md     ← DRY, simple first, no over-engineering
    02-security.md         ← Validation, pas de secrets, OWASP top 10
    03-error-handling.md   ← Graceful errors, no silent failures
    04-git-hygiene.md      ← Commits atomiques, rien de sensible commité
  commands/
    setup.md               ← /setup — install deps + vérif .env
    health-check.md        ← /health-check — vérifier l'arsenal actif
  agents/
    onboarding.md          ← Agent d'intégration nouveau projet
```

---

## L'Arsenal (outils Claude activés)

### GSD — Get Shit Done
Workflows structurés pour l'autonomie et la gestion de projets complexes.
- Repo : https://github.com/gsd-build/get-shit-done
- Commandes : `/gsd:new-project`, `/gsd:plan-phase`, `/gsd:execute-phase`, `/gsd auto`

**Installation :**
```bash
git clone https://github.com/gsd-build/get-shit-done.git ~/.claude/plugins/get-shit-done
```

### Superpowers (obra/superpowers)
20+ skills premium : TDD, brainstorming, planification, exécution structurée.
- Repo : https://github.com/obra/superpowers
- Commandes : `/brainstorm`, `/write-plan`, `/execute-plan`

**Installation dans Claude Code :**
```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

### Superpowers Chrome
Contrôle direct du navigateur via Chrome DevTools Protocol.
- Repo : https://github.com/obra/superpowers-chrome
- Capacités : inspection DOM, network, console, scraping dynamique

### Skill-Creator (Anthropic Officiel)
Créer des skills production-ready avec évaluation et benchmarking.
- Plugin : https://claude.com/plugins/skill-creator
- Commande : `/skill-creator`

---

## La Pièce Centrale : project-context.md

C'est **le câble d'alimentation** du framework. Claude le lit en premier à chaque session et override les règles universelles avec les spécificités de ton projet.

**Ce qu'il doit contenir :**
- Mission du projet (2-3 phrases)
- Stack technique complète
- Architecture clé (fichiers importants)
- Règles métier critiques
- Variables d'environnement requises
- Workflow principal
- Ce qu'il ne faut JAMAIS faire

**Exemple rempli (The Student Place) :**
```markdown
# Project Context : The Student Place — TSP Scraper Engine

## Mission
Agent de sourcing data pour TSP, une app de découverte de restaurants étudiants à Paris.
Identifier, évaluer et injecter dans Supabase les meilleures adresses respectant les critères TSP.

## Stack
Frontend : React Native + Expo | Backend : Node.js | DB : Supabase (PostgreSQL)
Scraping : Playwright v1.50 | IA : Claude Haiku (token-efficient)

## Règles critiques
1. Toujours valider l'adresse via Nominatim avant insertion en DB
2. Mode pending par défaut — ne jamais push direct sans instruction
3. Score minimum requis : 60/100
4. Prix maximum : 14€
```

---

## Commandes disponibles

| Commande | Description |
|----------|-------------|
| `/setup` | Installe les dépendances, vérifie .env |
| `/health-check` | Vérifie l'arsenal (GSD, Superpowers, DB) |
| `/gsd:quick` | Tâche rapide GSD |
| `/gsd auto` | Mode autopilote complet |
| `/brainstorm` | Brainstorming structuré (Superpowers) |
| `/write-plan` | Créer un plan d'implémentation |
| `/skill-creator` | Créer un nouveau skill |

---

## Mettre à jour le framework

```bash
git clone https://github.com/abyane-eigenflow/Super-Mega-Claude-Instruction.git
# Modifier les fichiers
git add . && git commit -m "feat: ..."
git push origin main
```

Les projets existants peuvent se mettre à jour en re-copiant les fichiers du framework.
