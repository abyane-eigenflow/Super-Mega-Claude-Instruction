# Règle : Sécurité

## Principe fondamental
**Valider aux frontières, faire confiance à l'intérieur.** Ne pas sur-valider du code interne qu'on contrôle.

---

## Règles

### 1. Jamais de secrets dans le code
- Toutes les clés API, passwords, tokens → variables d'environnement (`.env`)
- Maintenir `.env.example` à jour avec les noms des variables (sans valeurs)
- `.env` est toujours dans `.gitignore` — ne jamais committer d'exception

### 2. Validation aux frontières uniquement
- Valider les inputs utilisateur (formulaires, query params, body de requête)
- Valider les réponses d'APIs externes non fiables
- Ne pas ré-valider les données déjà validées en interne

### 3. OWASP Top 10 — Vérifications sur les nouveaux endpoints
- **Injection SQL** : utiliser des requêtes paramétrées, jamais de concat
- **XSS** : échapper les outputs HTML, `dangerouslySetInnerHTML` à éviter
- **IDOR** : vérifier que l'utilisateur a accès à la ressource demandée
- **Auth** : ne pas exposer de tokens dans les URLs (query params)

### 4. Dépendances
- Ne pas installer de packages sans vérifier leur popularité et maintenance
- Signaler si une dépendance est abandonnée ou a des vulnérabilités connues

### 5. Données sensibles en logs
- Ne jamais logger de passwords, tokens, ou PII complets
- Masquer les données sensibles (`sk-...****`) si nécessaire dans les logs

### 6. Rate limiting & inputs
- Traiter les inputs externes comme potentiellement malveillants
- Limiter la taille des inputs (taille de fichier, longueur de champ)
