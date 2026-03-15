# Règle : Gestion des Erreurs

## Principe fondamental
**Les erreurs silencieuses sont des bugs cachés.** Une erreur qui passe inaperçue cause des dégâts dix fois plus importants qu'une erreur visible.

---

## Règles

### 1. Jamais de catch vide
```js
// ❌ Interdit
try { ... } catch (e) {}
.catch(() => {})

// ✅ À la place
try { ... } catch (e) {
  console.error('[contexte] Erreur:', e.message);
  // et selon le cas : throw, return null, ou fallback
}
```

### 2. Messages d'erreur utiles
- Inclure le contexte : `[NomFonction] Erreur lors de X : message`
- Inclure les valeurs qui ont causé l'erreur si non-sensibles
- Éviter les messages génériques : `"Une erreur s'est produite"` ne dit rien

### 3. Propagation intentionnelle
- Décider explicitement si une erreur doit : remonter (`throw`), être ignorée (avec commentaire), ou déclencher un fallback
- Ne pas avaler les erreurs par accident

### 4. Graceful degradation
- Si une fonctionnalité optionnelle échoue, continuer sans elle
- Si une fonctionnalité critique échoue, échouer clairement et tôt
- Distinguer les erreurs récupérables des erreurs fatales

### 5. Logging des erreurs critiques
- Les erreurs de production (DB, API externe, auth) → loggées avec timestamp et contexte
- Les erreurs de validation utilisateur → ne pas logger (bruit)

### 6. Async/Await
```js
// ✅ Toujours await dans un try/catch ou avec .catch()
const data = await fetchData().catch(err => {
  console.error('[fetchData] Échec:', err.message);
  return null; // fallback explicite
});
```

### 7. Types d'erreur
- Créer des types d'erreur personnalisés pour les erreurs métier importantes
- Utiliser les codes d'erreur HTTP corrects (400 vs 500 vs 404)
