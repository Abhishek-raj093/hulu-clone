# 🎬 Hulu Clone

<p align="center">
  <img src="public/Hero.png" alt="Hulu Clone homepage screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-TMDB-01D277?style=for-the-badge&logo=themoviedatabase&logoColor=white" alt="TMDB" />

</div>

---

## 📖 Overview

> **Hulu Clone** is a responsive streaming interface inspired by Hulu. It features a cinematic hero section, responsive navigation, genre-based movie collections, horizontal sliders, and dynamically loaded TMDB artwork.

Built with **React 18**, **TypeScript**, **Vite**, **Tailwind CSS 3**, **Axios**, and **React Icons**, the application delivers a polished movie-discovery experience on desktop and mobile devices.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Discover Popular Movies** | View a popular TMDB movie in the full-width hero banner |
| **Browse Genres** | Explore Action, Adventure, Animation, Comedy, and Crime collections |
| **Navigate the Interface** | Use desktop menu links or the mobile dropdown |
| **Scroll Movie Lists** | Move through horizontal genre carousels |
| **Preview Movie Cards** | Hover over cards to reveal interactive visual effects |
| **View Movie Artwork** | Load movie titles and backdrop images dynamically from TMDB |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🎬 1. Discover</h3>
      <p>Open the app and see a popular movie in the hero section.</p>
    </td>
    <td width="33%" align="center">
      <h3>🎞️ 2. Browse Genres</h3>
      <p>Explore curated movie rows for different genres.</p>
    </td>
    <td width="33%" align="center">
      <h3>➡️ 3. Explore Movies</h3>
      <p>Use the slider controls to browse each genre collection.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React renders reusable UI sections, TMDB provides live movie data, and Tailwind CSS creates the responsive layout.

## ✨ Features

- 📱 Responsive desktop and mobile navigation
- 🎬 Full-width popular-movie hero banner
- 🎞️ Genre-based movie collections
- ➡️ Horizontal movie sliders with previous and next controls
- 🖼️ Dynamic movie posters and backdrop artwork
- 🧩 Reusable movie cards and list components
- ⏳ Movie list skeleton support
- 🌙 Dark, streaming-focused Tailwind interface
- 🔍 Search icon and profile controls
- 🧭 Mobile dropdown menu

## 🛠️ Tech Stack

- ⚛️ React 18
- 🟦 TypeScript
- ⚡ Vite
- 🎨 Tailwind CSS 3
- 🌐 Axios
- 🎯 React Icons
- 🎬 TMDB API

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A TMDB API key
- A modern browser such as Chrome, Edge, Firefox, or Safari
- Visual Studio Code or another code editor

Check the installed versions:

```bash
node --version
npm --version
```

### 📂 Open the Project

```bash
cd D:\hulu-clone
```

The project can also be opened directly through Visual Studio Code.

### 📦 Install Dependencies

Install the dependency versions in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### 🔑 Configure TMDB

The TMDB API key is currently configured in `src/Services/GlobalApi.tsx`. Replace the existing key value with your own API key:

```ts
const api_key = 'YOUR_TMDB_API_KEY'
```

For a safer setup, move the key to a Vite environment variable before deploying the app.

Example environment configuration:

```env
VITE_TMDB_API_KEY=YOUR_TMDB_API_KEY
```

Then reference it in `src/Services/GlobalApi.tsx`:

```ts
const api_key = import.meta.env.VITE_TMDB_API_KEY
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite automatically reloads the page whenever source files change. Press `Ctrl+C` to stop the server.

To use another port:

```bash
npm run dev -- --port 3000
```

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Confirm that the navigation, hero banner, genre rows, movie cards, and slider controls render correctly.

Before finishing changes, run:

```bash
npm run build
```

## 🧪 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the app for production |
| `npm run preview` | Preview the production build locally |

## 🔗 Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| `Navigation` | `Header.tsx` | Hulu-style logo, menu links, search icon, and mobile dropdown |
| `Hero` | `Hero.tsx` | Popular-movie backdrop and title |
| `Genre Lists` | `GenereMovieList.tsx` | Displays the first five genre collections |
| `Movie Slider` | `MovieList.tsx` | Fetches and horizontally scrolls movies by genre |
| `Movie Card` | `MovieCard.tsx` | Displays individual movie artwork and title |
| `Loading State` | `MovieListSkelton.tsx` | Provides a reusable loading placeholder |
| `API Service` | `GlobalApi.tsx` | Handles popular-movie and genre API requests |

## 🎨 Customization

- Update genre names and IDs in `src/Constant/GenresList.tsx`.
- Change the number of displayed genre rows in `src/Components/GenereMovieList.tsx`.
- Replace the Hulu logo in `src/assets/Images/logo.png`.
- Replace the README and preview artwork in `public/Hero.png`.
- Adjust global colors and typography in `src/index.css`.
- Extend Tailwind utilities through `tailwind.config.js`.
- Update the app composition in `src/App.tsx`.
- Change API requests or TMDB endpoints in `src/Services/GlobalApi.tsx`.

## 🌐 Browser Support

- 🌐 Google Chrome
- 🔷 Microsoft Edge
- 🦊 Mozilla Firefox
- 🧭 Safari
- ⚙️ Other modern browsers with ES module support

## 🔍 Troubleshooting

> 💡 **Quick tip:** Check the terminal and browser console first. Most setup issues are related to dependencies, ports, TMDB configuration, API responses, or asset paths.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Dependencies Cannot Be Installed</h3>
      <p><strong>Symptoms:</strong> npm reports missing packages or exits with installation errors.</p>
      <p><strong>Try this:</strong></p>
      <p>Confirm that Node.js and npm are installed, open the terminal inside the project folder, and reinstall dependencies using the package lock file.</p>
      <p>Also remove an interrupted <code>node_modules</code> folder before retrying.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🚪 Port 5173 Is Already in Use</h3>
      <p><strong>Symptoms:</strong> Vite cannot start on the default local address.</p>
      <p><strong>Try this:</strong></p>
      <p>Start the development server with port 3000 instead. Open <code>http://localhost:3000</code>, or use the alternate URL printed in the terminal.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔑 TMDB Movies Do Not Load</h3>
      <p><strong>Symptoms:</strong> The hero or genre rows appear empty.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>The TMDB API key is valid.</li>
        <li>The key is configured in <code>GlobalApi.tsx</code>.</li>
        <li>The browser has network access to TMDB.</li>
        <li>The browser console does not contain a request or CORS error.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🖼️ Images Do Not Load</h3>
      <p><strong>Symptoms:</strong> Blank image areas or broken artwork appear.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>Imported asset paths match files in <code>src/assets/</code>.</li>
        <li>TMDB image paths are returned by the API.</li>
        <li>File and directory capitalization is exact.</li>
        <li>Vite is restarted after moving or renaming assets.</li>
      </ul>
    </td>
  </tr>
</table>

### ✅ Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| 🟢 Node.js | Installed and available in the terminal |
| 🟢 npm | Installed with Node.js |
| 🟢 TMDB API Key | Configured and valid |
| 🟢 Dependencies | `node_modules/` is created successfully |
| 🟢 Development Server | Vite prints a local URL |
| 🟢 Browser Page | Hero, navigation, genre rows, and cards are visible |
| 🟢 Production Build | `npm run build` finishes successfully |

## 📁 Project Structure

```text
hulu-clone/
├── public/
│   ├── Hero.png
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── Images/
│   │   │   └── logo.png
│   │   ├── index.tsx
│   │   └── react.svg
│   ├── Components/
│   │   ├── Header.tsx
│   │   ├── Hero.tsx
│   │   ├── GenereMovieList.tsx
│   │   ├── MovieList.tsx
│   │   ├── MovieCard.tsx
│   │   └── MovieListSkelton.tsx
│   ├── Constant/
│   │   └── GenresList.tsx
│   ├── Screen/
│   │   └── Home.tsx
│   ├── Services/
│   │   └── GlobalApi.tsx
│   ├── App.tsx
│   ├── App.css
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.ts
├── tsconfig.json
├── tsconfig.node.json
└── README.md
```

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Improve keyboard and touch navigation |
| 🟢 | Add additional accessible labels |
| 🟡 | Implement working navigation routes |
| 🟡 | Add movie detail sections |
| 🟡 | Add search functionality |
| 🟡 | Move the TMDB key to environment variables |
| 🔵 | Replace placeholder profile controls |
| 🔵 | Add automated component and end-to-end tests |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📝 Development Notes

> A lightweight, component-driven streaming interface built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🎬 **Content** | Popular movies and genre collections are loaded from TMDB |
| 🎨 **Design System** | Tailwind CSS defines layouts, spacing, breakpoints, and typography |
| 🖼️ **Assets** | Local branding is stored in `src/assets/Images/` |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | Major page areas are separated into reusable React components |
| 🌐 **API Integration** | Axios requests are centralized in `GlobalApi.tsx` |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>

## ⚖️ License

This project is created for educational and demonstration purposes. Hulu and TMDB are not affiliated with this project.
