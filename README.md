# habit. 🌱

> Tracker d'habitudes intelligent, bienveillant et accessible.

**habit.** est une app de suivi d'habitudes qui comprend que la vie n'est pas toujours facile — pour tout le monde, quelles que soient les contraintes physiques, mentales ou sociales.

## Features

- 🏠 **Dashboard Today** — vue du jour, score global, anneau de progression
- 💧 **Habitudes flexibles** — N fois par jour / semaine / mois, icône et couleur custom
- 🔥 **Streaks & Score** — série de jours consécutifs + score global /10
- 🛡️ **Jour Difficile** — déclare une journée difficile (physique / émotionnel / social) sans briser ta série
- 💡 **Conseils adaptatifs** — 15 conseils rotatifs dont des conseils accessibilité, faible énergie et lien social
- 📊 **Stats** — graphiques barres + calendrier grille GitHub-style par habitude
- 🏆 **Badges** — récompenses débloquables
- 🌙 **Dark mode** — automatique selon les préférences système

## Stack

**Web (v1 — actuelle)**
- HTML / CSS / JS vanilla — zéro dépendance
- localStorage pour la persistance offline-first
- Déployable sur Vercel en 1 clic

**Mobile (v2 — à venir)**
- React Native + Expo (iOS & Android)
- Zustand + React Query
- SQLite via expo-sqlite
- Supabase (backend v2)

## Lancer en local

```bash
# Option 1 — ouvrir directement
open index.html

# Option 2 — serveur local
npx serve .
```

## Déployer sur Vercel

```bash
npx vercel --prod
```

---

*habit. v2.0 — Mai 2025 · Web-first, puis mobile*
