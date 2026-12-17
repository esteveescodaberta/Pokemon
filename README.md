# Pokédex & Team Builder

A responsive Pokédex and team-building web application built with React and PokéAPI (GraphQL `v1beta2` & REST `v2`), designed for fast browsing across 1,025 Pokémon with resilient data loading, lazy batch rendering, and a custom 6-slot team builder.

<p>
  <a><img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React" /></a>
  <a><img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite" /></a>
  <a><img src="https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=react-router&logoColor=white" alt="React Router" /></a>
  <a><img src="https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white" alt="GraphQL" /></a>
  <a><img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white" alt="Netlify" /></a>
</p>

🔗 **[Live Demo](https://pokedex-team-builder.netlify.app/)**

<p align="center">
  <a href="https://pokedex-team-builder.netlify.app/">
    <img src="./src/images/image.png" alt="Pokédex & Team Builder Preview" width="80%" />
  </a>
</p>

## Engineering Highlights

- **Resilient API Pipeline (Cache → GraphQL → REST):** `PostList.jsx` checks `localStorage` (`pokedex_list_v1`) first, queries PokéAPI GraphQL `v1beta2` with a `5s` `AbortController` timeout, and automatically falls back to REST `v2` (list + 18 parallel type requests via `Promise.all`) with unmount cleanup and visible error states.
- **Lazy Batch Rendering:** Renders 1,025 Pokémon in batches of 20 using `IntersectionObserver` (`500px` lookahead buffer), native `loading="lazy"` images, and automatic sprite fallbacks on error.
- **Smart Search, Filtering & Caching:** Live dropdown search on Home (800 Pokémon, parsing IDs directly from list URLs), modal controls for 18-type filtering and sorting, memoized filtering (`useMemo`) in Favorites, and daily `localStorage` caching for the *Pokémon of the Day*.
- **Parallel Detail Fetching & Type Math:** Dynamic routes (`/postdetail/:id`) load base data, species metadata, damage relations, and evolution chains in parallel (`Promise.all`), recursively traverse evolutions, and compute combined dual-type weaknesses (`×2`/`×0.5`/`×0`) and super-effective matchups.
- **Context-Driven 6-Slot Team Builder:** Create, rename (auto-promoting edited teams), and delete teams with `3×2` slot grids. Uses React Router navigation state (`selectionMode` / `viewOnlyMode`) to reuse catalog and detail views across workflows.
- **Responsive UI & Navigation:** Responsive CSS layout paired with a floating pill bottom navigation bar and active-state SVG icon switching (`useLocation`).

## Project Structure

```text
src/
├── components/
│   ├── Home.jsx / .css          # Dashboard, quick search, daily Pokémon & previews
│   ├── PostList.jsx / .css      # 1,025 catalog, resilient fetch & infinite scroll
│   ├── PostDetail.jsx / .css    # Stats, type matchups, evolutions & 3 header modes
│   ├── Teams.jsx / .css         # 6-slot team builder & inline team editing
│   ├── FavoritesPage.jsx / .css # Saved Pokémon with memoized filter & sort modals
│   ├── Footer.jsx / .css        # Floating bottom navigation with active states
│   └── Header.jsx               # Shared header component
├── context/
│   ├── FavoritesContext.jsx     # Global favorites state provider
│   └── TeamsContext.jsx         # Global teams state provider
├── images/
│   └── image.png                # README preview screenshot (+ custom SVG icons & artwork)
├── App.jsx / .css               # Route definitions & responsive main layout
├── index.css                    # Base styles & Inter font setup
└── main.jsx                     # Context providers & BrowserRouter root
```

## Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/esteveescodaberta/Pokemon.git](https://github.com/esteveescodaberta/Pokemon.git)
   cd Pokemon
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

*(No `.env` file or API key is required — PokéAPI endpoints are public.)*

## Collaboration

<<<<<<< HEAD
Originally built as a collaborative university project in [`raquelcusa/Pokemon`](https://github.com/raquelcusa/Pokemon). This fork (`esteveescodaberta/Pokemon`) hosts the live Netlify deployment and adds the GraphQL `v1beta2` update, `localStorage` caching, and automatic REST `v2` fallback.
=======
Originally built as a collaborative university project in [`raquelcusa/Pokemon`](https://github.com/raquelcusa/Pokemon). This fork (`esteveescodaberta/Pokemon`) hosts the live Netlify deployment and adds the GraphQL `v1beta2` update, `localStorage` caching, automatic REST `v2` fallback, and SPA redirect configuration.
>>>>>>> 2817c9e1fa89f2d1ba48456adf7d859f0a7bf1ed
