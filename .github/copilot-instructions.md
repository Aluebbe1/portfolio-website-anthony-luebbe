This application is a personal developer portfolio built with Vue 3, Vite, JavaScript, and Vue Router, deployed on Netlify.

## Architecture & Coding Conventions

- Use Vue 3 `<script setup>` Composition API consistently across all components.
- Keep components modular, clean, and well-organized; reuse existing components and CSS variables where possible.
- Avoid adding heavy or unnecessary third-party npm dependencies unless explicitly approved.

## Preserving Existing Functionality

- Preserve all existing Vue Router routes, navigation links, and page transitions.
- Maintain the existing GitHub API integration that fetches and displays repositories (including the Habit Tracker project).
- Keep all existing personal content, contact details, and resume/project information intact unless asked to enhance its layout.

## Design & User Experience

- Prioritize a clean, modern, employer-ready aesthetic with clear visual hierarchy, strong contrast, and consistent spacing.
- Ensure all layouts, grids, and navigation elements are fully responsive across desktop, tablet, and mobile viewports.

## Workflow & Verification

- Always review the codebase and explain proposed changes clearly before modifying any files.
- After making changes, verify there are no syntax or build errors by running `npm run build`.
