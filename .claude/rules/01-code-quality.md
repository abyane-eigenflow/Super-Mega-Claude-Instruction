# Règle : Qualité du Code

## Principe fondamental
**Simple d'abord.** La complexité doit être justifiée par un besoin réel, pas anticipée.

---

## Règles

### 1. Simplicité avant tout
- Toujours essayer l'approche la plus simple en premier
- Trois lignes similaires valent mieux qu'une abstraction prématurée
- Ne créer des helpers/utilities que pour des opérations répétées 3+ fois

### 2. DRY — Don't Repeat Yourself
- Factoriser uniquement ce qui est réellement dupliqué
- Pas de factorisation préventive pour un usage hypothétique futur

### 3. Lisibilité > Cleverness
- Un nom de variable clair vaut mieux qu'un commentaire explicatif
- Éviter les one-liners obscurs même si "élégants"
- Préférer la verbosité explicite aux abréviations cryptiques

### 4. Pas d'over-engineering
- Ne pas ajouter de feature flags pour du code qu'on peut simplement changer
- Ne pas créer de couches d'abstraction sans cas d'usage concret
- Ne pas concevoir pour des requirements hypothétiques futurs

### 5. Commentaires ciblés
- Ne pas commenter ce qui est évident depuis le code
- Commenter uniquement la logique non-intuitive ou les décisions surprenantes
- Pas de commentaires de type `// incrémente i` sur `i++`

### 6. Pas de code mort
- Supprimer le code commenté au lieu de le laisser en commentaire
- Pas de variables déclarées et non utilisées
- Pas de `console.log` de debug laissés en production
