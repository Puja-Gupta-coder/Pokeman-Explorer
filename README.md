# Pokémon Explorer

Pokémon Explorer is a custom React project built for the final project stage. It uses the public PokeAPI to display Pokémon data, supports search and filtering, and includes a favorites feature using local storage.

Project pitch link: https://www.loom.com/share/b159fad43f404c1c97359feb062af961

## Features

- Search Pokémon by name
- Filter by type
- Display a reusable Pokémon card grid
- View a separate details page for each Pokémon
- Save favorites locally in the browser
- Graceful fallback to demo data when the live API is unavailable
- Responsive design for desktop and mobile layouts

## Tech stack

- React
- Vite
- React Router
- PokeAPI
- Oxlint

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

## Deployment

The project is configured for GitHub Pages. Push changes to the
`stage-1-frontend-and-api` branch to run the deployment workflow in the GitHub
Actions tab. In the repository settings, set **Pages → Build and deployment →
Source** to **GitHub Actions**.

Expected site URL after the first successful deployment:
https://puja-gupta-coder.github.io/Pokeman-Explorer/

Pokémon data is cached in the browser for 24 hours after it is fetched, reducing
repeat PokeAPI requests from that browser. The initial fetch still requests
details for the full list.

## Project note

The app includes a mock fallback dataset so the UI remains fully usable in demo scenarios when the external API is unavailable. This helps maintain a complete user experience during instructor review.
