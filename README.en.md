[Français](README.md)

# Multi-city Weather

React application to check weather for cities worldwide: favorites dashboard, search with debounce, city detail page, and 404 page.

## Context

- **Course** : Client-side Web Framework (React)
- **Session** : Fall 2026
- **Institution** : Collège Ahuntsic (AEC Web Programming)

## Team Work

Team work — William Duplessis completed the entire project.

## Professor-provided Base

Professor-provided base — the code is a faithful copy of the submission, without dependency folders, editor config files, or secrets.

## Features

- **Dashboard** (`/`) : displays favorite cities with their current weather
- **City Search** (`/rechercheVille`) : lists 20 random cities and provides a search bar with debounce
- **City Detail** (`/ville/:id`) : complete weather (current, hourly, daily) for a selected city
- **404 Page** : shown for any unknown route
- **Favorites** : managed via Context API and persisted in localStorage
- **Custom Hooks** : `useFetch`, `useDebounce`, `useLocalStorage`

## Technologies

- React 19
- Vite 8
- React Router 8
- Context API + custom hooks
- APIs: [Open-Meteo](https://open-meteo.com/) (weather & geocoding), [CountriesNow](https://countriesnow.space/) (city list)
- Oxlint for linting

## Running the Project

```bash
npm install
npm run dev
```

Then open the displayed address (default http://localhost:5173).

## Structure

```
src/
├── components/       # Reusable components
├── context/          # FavorisProvider, useFavoris
├── hooks/            # useFetch, useDebounce, useLocalStorage
├── pages/            # Dashboard, RechercheVille, Ville, NotFound
├── services/         # API calls (open-meteo, countriesnow)
├── App.jsx           # Main routes
└── main.jsx          # Entry point
```

## License

MIT — see [LICENSE](LICENSE).

## Author

William Duplessis