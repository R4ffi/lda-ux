# LDA UX

A browser-based dashboard built with React, TypeScript, Vite, and Material UI.

## Requirements

- Node.js and npm

## Run locally

From the project directory:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite in your browser.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Type-check the project and create a production build in `dist/`. |
| `npm run preview` | Serve the production build locally for preview. |

## Project structure

```text
src/
  components/   Dashboard layout and employee list, detail, and form views
  data/         Employee model, validation, and localStorage-backed data operations
  hooks/        Dialog and notification providers
  theme/        Material UI theme and component customizations
  CrudDashboard.tsx
  main.tsx
```

## Technology

- React and TypeScript
- Vite
- Material UI, including MUI X Data Grid and Date Pickers
- React Router
- Day.js