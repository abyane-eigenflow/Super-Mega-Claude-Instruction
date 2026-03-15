# Règle : Git Hygiene

## Principe fondamental
**Un commit = une unité logique de travail.** L'historique git doit être lisible comme un journal de bord.

---

## Règles absolues

### 1. Ne JAMAIS committer
```
node_modules/      ← toujours dans .gitignore
venv/ / .venv/     ← toujours dans .gitignore
.env               ← secrets — JAMAIS, même par erreur
dist/ / build/     ← artefacts générés
*.log              ← logs
.DS_Store          ← fichiers OS
```

Si ces fichiers apparaissent dans `git status`, vérifier `.gitignore` avant tout commit.

### 2. Commits atomiques
- Un commit = un fix, une feature, ou un refactor
- Pas de commits "WIP" ou "misc" en production
- Pas de commits avec 15 fichiers modifiés sans lien entre eux

### 3. Messages conventionnels
```
feat: ajouter le scraping des horaires Google Maps
fix: corriger le sélecteur .ylH6lf pour les horaires
chore: mettre à jour les dépendances npm
refactor: extraire parseTimeSlots en fonction utilitaire
docs: mettre à jour README avec les nouvelles commandes
test: ajouter les tests du parser d'horaires
```
Format : `type: description courte en minuscules (< 72 chars)`

### 4. Pas de `--no-verify`
- Ne jamais bypasser les hooks git (`--no-verify`) sauf instruction explicite
- Si un hook échoue, corriger le problème sous-jacent

### 5. Branches descriptives
```
feat/scraping-horaires
fix/nominatim-adresses
chore/update-playwright
```

### 6. Avant chaque push
```bash
git status          # Vérifier qu'aucun fichier sensible n'est staged
git diff --staged   # Relire les changements
```

### 7. Rebase > Merge (pour les branches feature)
- Préférer `git rebase main` sur les branches feature pour garder un historique linéaire
- `git merge` pour les merges de production documentés
