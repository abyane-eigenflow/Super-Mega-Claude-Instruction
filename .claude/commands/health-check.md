---
name: health-check
description: Vérifie que l'arsenal Claude complet est actif (GSD, Superpowers, Skill-Creator, Browser, DB). Diagnostique ce qui manque et fournit les commandes d'installation.
---

# /health-check — Vérification de l'Arsenal

## Ce que fait /health-check

### 1. GSD (Get Shit Done)
```
- [ ] Plugin GSD installé dans ~/.claude/plugins/ ?
- [ ] Commandes /gsd:* disponibles ?
- Statut : ✅ Actif | ⚠️ Partiellement actif | ❌ Non installé
```

Si absent :
```bash
# Installer GSD
git clone https://github.com/gsd-build/get-shit-done.git ~/.claude/plugins/get-shit-done
# OU via Claude Code marketplace si disponible
```

### 2. Superpowers (obra/superpowers)
```
- [ ] Plugin Superpowers installé ?
- [ ] Commandes /brainstorm, /write-plan, /execute-plan disponibles ?
- Statut : ✅ Actif | ❌ Non installé
```

Si absent :
```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

### 3. Skill-Creator (Anthropic Officiel)
```
- [ ] Plugin Skill-Creator installé ?
- [ ] Commande /skill-creator disponible ?
- Statut : ✅ Actif | ❌ Non installé
```

Si absent : https://claude.com/plugins/skill-creator

### 4. Browser / Playwright (si projet web)
```bash
[ -f package.json ] && grep -q "playwright" package.json && \
  (npx playwright --version && echo "✅ Playwright OK") || echo "⚠️ Playwright non installé"
```

Si absent : `npm install playwright && npx playwright install chromium`

### 5. Connexion Base de Données (si applicable)
- Tester la connexion DB avec les credentials du .env
- Afficher : `✅ DB connectée` ou `❌ Connexion échouée : [erreur]`

### 6. Rapport Final
```
ARSENAL STATUS
──────────────────────────────
GSD              ✅ Actif
Superpowers      ✅ Actif
Skill-Creator    ❌ Non installé → [commande d'install]
Playwright       ✅ v1.50.0
DB Connection    ✅ Connectée
──────────────────────────────
1 outil manquant — voir instructions ci-dessus
```
