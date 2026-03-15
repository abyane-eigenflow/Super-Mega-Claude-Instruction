---
name: setup
description: Vérifie et installe toutes les dépendances du projet. Valide la configuration .env. À lancer au démarrage sur un nouveau projet ou après un clone.
---

# /setup — Initialisation du Projet

## Quand utiliser
- Premier démarrage sur un nouveau projet
- Après un `git clone` d'un repo existant
- Après avoir ajouté de nouvelles dépendances

## Ce que fait /setup

### 1. Vérifier project-context.md
```
- [ ] project-context.md existe et est rempli (pas de placeholders [...])?
- Si non → demander à l'utilisateur de le remplir avant de continuer
```

### 2. Installer les dépendances
```bash
# Node.js
[ -f package.json ] && npm install

# Python
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ]   && pip install -e .

# Playwright (si présent dans package.json)
grep -q "playwright" package.json 2>/dev/null && npx playwright install chromium
```

### 3. Vérifier la configuration .env
```bash
# Copier .env.example si .env absent
[ -f .env.example ] && [ ! -f .env ] && cp .env.example .env

# Lister les variables manquantes (vides dans .env)
grep "=$" .env 2>/dev/null && echo "⚠️ Variables à remplir dans .env"
```

### 4. Vérifier la connexion base de données
Si le projet utilise Supabase/PostgreSQL/MongoDB :
- Tester la connexion avec les credentials du .env
- Signaler si la connexion échoue

### 5. Rapport final
```
✅ Dépendances installées
✅ .env configuré
⚠️ Variables manquantes : [liste]
❌ Connexion DB échouée : [détail]
```

## Output attendu
Un rapport clair avec le statut de chaque étape et les actions requises de l'utilisateur.
