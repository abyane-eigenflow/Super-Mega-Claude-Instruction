# Project Context : [NOM DU PROJET]
> **Project Bridge** — Ce fichier est chargé automatiquement au démarrage de chaque session Claude. Il prime sur CLAUDE.md pour toutes les règles projet-spécifiques.
> Remplace tous les placeholders `[...]` avant de commencer à travailler.

---

## 🎯 Mission du Projet

[Description en 2-3 phrases : Qu'est-ce que ce projet fait ? Pour qui ? Quel problème résout-il ?]

**Exemple :** *TSP est une app mobile de découverte de restaurants étudiants à Paris. L'objectif est d'identifier et d'afficher les meilleures adresses entre 5€ et 13€ dans les zones universitaires.*

---

## 🛠️ Stack Technique

```
Frontend   : [Ex: React + Vite / Next.js / React Native + Expo]
Backend    : [Ex: Node.js + Express / FastAPI / Supabase Edge Functions]
Base de données : [Ex: Supabase (PostgreSQL) / MongoDB / PlanetScale]
Auth       : [Ex: Supabase Auth / NextAuth / Clerk]
Hébergement : [Ex: Vercel / Railway / Fly.io / AWS]
Autres     : [Ex: Playwright pour scraping / Stripe pour paiements]
```

---

## 📁 Architecture Clé

> Lister uniquement les fichiers/dossiers importants — pas tout le projet.

```
[PROJET]/
├── [fichier-principal]           ← [rôle]
├── [dossier-src/]
│   ├── [composant-clé.tsx]       ← [rôle]
│   └── [service-clé.ts]          ← [rôle]
├── .env.example                  ← Variables requises
└── [autre-fichier-important]     ← [rôle]
```

**Fichiers de référence obligatoires** (lire avant de commencer) :
- `[chemin/vers/schema.md]` — Structure de la base de données
- `[chemin/vers/criteres.md]` — Règles métier principales
- `[autre-doc-clé]` — [rôle]

---

## 🔑 Variables d'Environnement Requises

> **Noms uniquement** — ne jamais mettre les valeurs ici.

```bash
# Base de données
DATABASE_URL=
SUPABASE_URL=
SUPABASE_SERVICE_KEY=    # Clé service role (pas anon)

# APIs externes
[NOM_API]_KEY=
[NOM_SERVICE]_SECRET=

# Config app
NODE_ENV=development
PORT=3000
```

→ Copier `.env.example` en `.env` et remplir les valeurs.

---

## 📜 Règles Métier Spécifiques

> Ces règles **overrident** les règles universelles de `.claude/rules/`.

```
1. [Règle critique #1 — ex: "Toujours valider l'adresse via Nominatim avant d'insérer en DB"]
2. [Règle critique #2 — ex: "Prix maximum acceptable : 14€"]
3. [Règle critique #3 — ex: "Mode pending par défaut — ne jamais push direct sans instruction"]
4. [Règle critique #4]
```

---

## 🗄️ Schéma Base de Données (Résumé)

> Pour le détail complet, voir `[chemin/vers/schema]`.

**Tables principales :**

| Table | Rôle | Champs critiques |
|-------|------|-----------------|
| `[table_1]` | [rôle] | `[champ_clé]`, `[champ_format_spécial]` |
| `[table_2]` | [rôle] | `[champ_clé]` |

**Formats critiques :**
```sql
-- Exemple de format non-standard à respecter :
-- POINT(longitude, latitude)  ← longitude EN PREMIER
location = POINT(2.3522, 48.8566)
```

---

## ⚡ Commandes Slash Disponibles

> Commandes spécifiques à ce projet (en plus de GSD/Superpowers).

```
/[commande-1]     — [description]
/[commande-2]     — [description]
/setup            — Vérifier et installer les dépendances
/health-check     — Vérifier l'arsenal Claude (GSD, Superpowers, DB connection)
```

---

## 🔄 Workflow Principal

```
[Étape 1] → [Étape 2] → [Étape 3] → [Résultat]

Ex TSP :
Scraping Maps → Évaluation score → Validation manuelle → Push Supabase
```

---

## 🚫 Ce qu'il ne faut JAMAIS faire

```
1. [Interdit critique #1 — ex: "Ne jamais push en table `restaurants` (live) sans autorisation"]
2. [Interdit critique #2 — ex: "Ne jamais supprimer de données en production"]
3. [Interdit critique #3]
```

---

## 📝 Notes & Contexte Additionnel

[Tout ce qui aide Claude à comprendre le projet sans devoir ré-expliquer à chaque session :
- Décisions d'architecture importantes et pourquoi
- Contraintes techniques connues
- État actuel du projet (phase, blockers)
- Contacts / ressources externes]
