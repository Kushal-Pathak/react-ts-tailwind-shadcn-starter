# React TS Tailwind shadcn Starter

A minimal, preconfigured starter project for building React applications without repeating the initial setup.

## Tech Stack

- React
- TypeScript
- Vite
- Tailwind CSS v4
- shadcn/ui (Base UI + Nova)
- Lucide Icons
- ESLint

## Getting Started

Clone the repository and run:

```bash
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run lint` | Check code quality |
| `npm run preview` | Preview the production build |

## Adding shadcn/ui Components

```bash
npx shadcn@latest add button card
```

## Path Aliases

Absolute imports are configured using `@/`:

```tsx
import { Button } from "@/components/ui/button";
```

## Features

- Preconfigured development environment
- Light and dark theme variables
- Reusable and customizable UI components
- TypeScript path aliases
- ESLint configured for React and shadcn/ui

Clone, customize, and start building.