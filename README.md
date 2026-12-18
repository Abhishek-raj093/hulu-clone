# 🎬 Hulu Clone

A responsive Hulu-inspired streaming interface that recreates the look and feel of a modern movie-discovery platform. Built with React, TypeScript, Vite, and Tailwind CSS, the application presents trending titles in a cinematic hero section and organizes additional movies into browsable genre collections.

Movie details, posters, and backdrop artwork are retrieved dynamically from The Movie Database (TMDB). The layout adapts for desktop and mobile devices, with responsive navigation, scrollable movie carousels, hover effects, and a dark, streaming-focused visual theme.

![Hulu Clone homepage](public/Hero.png)

## ✨ Features

- Responsive desktop and mobile navigation
- Full-width hero banner with a popular movie
- Movie rows grouped by genre
- Horizontal movie sliders with previous and next controls
- Skeleton and card components for movie content
- Tailwind-powered dark streaming UI

## 🛠️ Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- Axios
- TMDB API
- React Icons

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A TMDB API key

### 📦 Installation

```bash
npm install
```

### 🔑 TMDB API

The TMDB API key is currently configured in `src/Services/GlobalApi.tsx`. Replace the existing key value with your own TMDB API key:

```ts
const api_key = 'YOUR_TMDB_API_KEY'
```

For a safer setup, move the key to a Vite environment variable before deploying the app.

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal, typically `http://localhost:5173`.

## 🧪 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the app for production |
| `npm run preview` | Preview the production build locally |

## 📁 Project Structure

```text
src/
|-- Components/       Reusable navigation, hero, and movie components
|-- Constant/         Genre definitions
|-- Screen/           Page-level layouts
|-- Services/         TMDB API integration
|-- assets/           Local images and assets
|-- App.tsx           Root application component
`-- main.tsx          React entry point
```

## ⚖️ License

This project is created for educational and demonstration purposes. Hulu and TMDB are not affiliated with this project.
