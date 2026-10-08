<div align="center">

# Dish Quest

**Search recipes, read the ingredients and cooking time, and keep your favourites.**

![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=black)
![React Router](https://img.shields.io/badge/React_Router-6.16-CA4245?logo=reactrouter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-06B6D4?logo=tailwindcss&logoColor=white)
![Create React App](https://img.shields.io/badge/Create_React_App-5.0-09D3AC?logo=createreactapp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## About

Dish Quest is a recipe search app built with React. You type a dish into the search bar, it fetches matching
recipes from the public [Forkify API](https://forkify-api.herokuapp.com/), and you can open any of them to see
its ingredients, servings and cooking time. Recipes you like go into a Favourites list that is kept in the
browser's `localStorage`, so it survives a reload.

## Features

- **Search** from the navbar; results show as cards with the image, publisher and title
- **Recipe page** (`/recipe-item/:id`): image, publisher, servings, cooking time (converted to hours and
  minutes past 60 min), the ingredient list, and a "Get directions" link to the original source
- **Favourites** (`/favourites`): add or remove a recipe with one button; the navbar shows the count;
  saved in `localStorage`
- **Empty and error states**: an animated CSS frying pan when there is nothing to show, "No recipe found!"
  and network errors in the message area
- **404 page** for unknown routes, with a link back home
- **Netlify-ready**: `public/_redirects` sends every path to `index.html` so client-side routes work on reload

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 18 (Create React App, `react-scripts` 5) |
| Routing | React Router 6 |
| Styling | Tailwind CSS 3, plus plain CSS for the frying-pan animation |
| Data | Forkify API v2 (`/api/v2/recipes?search=…`, `/api/v2/recipes/:id`) |
| Persistence | `localStorage` (favourites) |

## Project structure

```text
src/
├── App.js                  # state (search, results, favourites), API calls, routes
├── index.js                # entry point, BrowserRouter
├── hooks/
│   └── useFetch.js         # loads one recipe by id
└── components/
    ├── Navbar.js           # logo, search form, Home / Favourites links
    ├── Home.js             # search results grid
    ├── Recipe.js           # recipe card
    ├── Recipeitem.js       # recipe detail page
    ├── Favourites.js       # saved recipes
    ├── NotFound.js         # 404 page
    ├── FryingPan.js        # animated empty-state illustration
    ├── fryingPanStyle.css
    └── Footer.js
public/
└── _redirects              # SPA fallback for Netlify
```

## Getting started

Prerequisites: Node.js 16+ and npm. No API key or environment variables are needed.

```bash
git clone https://github.com/sami999khan999/dish_quest.git
cd dish_quest
npm install
npm start         # dev server at http://localhost:3000
```

| Script | What it does |
|---|---|
| `npm start` | start the development server |
| `npm run build` | production build into `build/` |
| `npm test` | run the test runner (no tests are written yet) |

## Status

Finished practice project. It depends on the public Forkify API being online; if that API is down, searches
show an error.
