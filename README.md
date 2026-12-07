# Anthony Luebbe - Developer Portfolio

A responsive personal portfolio built with Vue 3, Vite, and Vue Router. It presents Anthony's background, education, technical skills, developer focus areas, and public GitHub repositories.

## Pages

- **Home** (`/`): professional introduction, headshot, and developer focus areas.
- **About** (`/about`): background, education, technical skills, and career goals.
- **Portfolio** (`/portfolio`): repositories fetched from the public GitHub API for `Aluebbe1`, with search and a featured `vue-habit-tracker` project.

## Development

Install dependencies and start the local development server:

```sh
npm install
npm run dev
```

Create a production build:

```sh
npm run build
```

The `public/_redirects` file configures Netlify to serve the Vue application for client-side routes.
