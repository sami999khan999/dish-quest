<div align="center">

# Dish Quest

**Search recipes, read the ingredients and cooking time, and keep your favourites.**

A recipe search app in React: type a dish, get matching recipes from the public Forkify API, open one for its ingredients, and save the ones you like in the browser.

![React](https://img.shields.io/badge/React-18-1a1b26?style=for-the-badge&logo=react&logoColor=7dcfff&labelColor=292e42) ![React Router](https://img.shields.io/badge/React_Router-6-1a1b26?style=for-the-badge&logo=reactrouter&logoColor=f7768e&labelColor=292e42) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42) ![Netlify](https://img.shields.io/badge/Netlify-live-1a1b26?style=for-the-badge&logo=netlify&logoColor=9ece6a&labelColor=292e42)

[**Live demo**](https://leafy-platypus-6954fd.netlify.app/) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">From a search to dinner, in three pages.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Search</b><br><sub>From the navbar; results come back as cards with image, publisher and title.</sub></td>
    <td width="33%" align="center" valign="top"><b>Recipe page</b><br><sub>Servings, cooking time in hours and minutes, ingredients, and a link to the directions.</sub></td>
    <td width="33%" align="center" valign="top"><b>Favourites</b><br><sub>One button to add or remove; the navbar counts them, and they survive a reload.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Empty and error states</b><br><sub>An animated CSS frying pan when there's nothing to show, and clear messages.</sub></td>
    <td align="center" valign="top"><b>404 page</b><br><sub>Unknown routes get a page of their own, with a way back home.</sub></td>
    <td align="center" valign="top"><b>Netlify-ready</b><br><sub><code>_redirects</code> sends every path to the app, so routes work on reload.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">No API key and no environment variables.</p>

> [!NOTE]
> Needs Node 16+. Searches depend on the public Forkify API being online.

```sh
git clone https://github.com/sami999khan999/dish-quest.git
cd dish-quest
npm install
npm start            # http://localhost:3000
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm start          # dev server
npm run build      # production build into build/
npm test           # the test runner (no tests yet)
```

```
src/App.js               state (search, results, favourites), API calls, routes
src/hooks/useFetch.js    loads one recipe by id
src/components/          navbar, results grid, recipe card and page, favourites, 404
public/_redirects        Netlify's rewrite to index.html
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Dish Quest</h3>
<p align="center"><a href="#dish-quest">Back to top</a> &nbsp;·&nbsp; <a href="https://leafy-platypus-6954fd.netlify.app/">Live demo</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/dish-quest/issues">Report an issue</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>
