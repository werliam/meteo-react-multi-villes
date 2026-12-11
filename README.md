[English](README.en.md)

# Météo multi-villes

Application React pour consulter la météo de villes du monde entier : tableau de bord des favoris, recherche avec debounce, page de détail par ville et page 404.

## Contexte

- **Cours** : Cadriciel Web côté client (React)
- **Session** : Automne 2026
- **Établissement** : Collège Ahuntsic (AEC Programmation web)

## Travail d'équipe

Travail d'équipe — William Duplessis a réalisé l'intégralité du projet.

## Base fournie par le prof

Base fournie par le prof — le code est une copie fidèle de la remise, sans dossiers de dépendances, sans fichiers de configuration d'éditeur ni secrets.

## Fonctionnalités

- **Tableau de bord** (`/`) : affiche les villes ajoutées aux favoris avec leur météo actuelle
- **Recherche de ville** (`/rechercheVille`) : liste 20 villes au hasard et propose une barre de recherche avec debounce
- **Détail d'une ville** (`/ville/:id`) : météo complète (actuelle, horaire, journalière) pour une ville sélectionnée
- **Page 404** : affichée pour toute route inconnue
- **Favoris** : gérés via Context API et persistés dans le localStorage
- **Hooks personnalisés** : `useFetch`, `useDebounce`, `useLocalStorage`

## Technologies

- React 19
- Vite 8
- React Router 8
- Context API + hooks personnalisés
- APIs : [Open-Meteo](https://open-meteo.com/) (météo & géocodage), [CountriesNow](https://countriesnow.space/) (liste de villes)
- Oxlint pour le linting

## Lancer le projet

```bash
npm install
npm run dev
```

Puis ouvrir l'adresse affichée (par défaut http://localhost:5173).

## Structure

```
src/
├── components/       # Composants réutilisables
├── context/          # FavorisProvider, useFavoris
├── hooks/            # useFetch, useDebounce, useLocalStorage
├── pages/            # Dashboard, RechercheVille, Ville, NotFound
├── services/         # Appels API (open-meteo, countriesnow)
├── App.jsx           # Routes principales
└── main.jsx          # Point d'entrée
```

## Licence

MIT — voir [LICENSE](LICENSE).

## Auteur

William Duplessis