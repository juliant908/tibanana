# Tibanana Website

This is the official website for Tibanana, a service that provides patient generation engines for medical authorities.

## 🚀 Project Overview

This project is built with [Astro](https://astro.build/) and styled with [Tailwind CSS](https://tailwindcss.com/). It is a static website with internationalization (i18n) support for English and Spanish.

## Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.png
│   └── favicon-dark.png
├── src/
│   ├── components/
│   │   ├── en/
│   │   └── ...
│   ├── i18n/
│   │   ├── es.json
│   │   └── en.json
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── en/
│   │   └── ...
│   └── styles/
│       └── global.css
├── astro.config.mjs
└── package.json
```

- **`public/`**: Contains static assets like the favicon.
- **`src/components/`**: Contains all the Astro components used in the project. The `en/` subdirectory contains the Spanish versions of the components.
- **`src/i18n/`**: Contains the JSON files for internationalization.
- **`src/layouts/`**: Contains the main layout for the pages.
- **`src/pages/`**: Contains the pages of the website. The `en/` subdirectory contains the Spanish versions of the pages.
- **`src/styles/`**: Contains the global CSS file.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).