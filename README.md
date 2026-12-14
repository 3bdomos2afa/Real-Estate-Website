# Real Estate Website

> [Illustrated case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/real-estate.md): what the project does, implementation choices and links into the source.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-live-success)](https://real-estate-website-nu-seven.vercel.app/)


A multi-page real estate listing website built with plain HTML, CSS and JavaScript.

Live demo: https://real-estate-website-nu-seven.vercel.app

## Preview

![Real Estate Website home page](docs/preview.svg)

> This is a front-end prototype. Sign-in and checkout-style forms are demos. Do not enter real credentials or payment details.

## What to explore

The home page introduces featured properties. The villa and apartment pages each have their own gallery assets, styles and JavaScript. The sign-in and sign-up pages demonstrate interface design without a backend.

## Pages

- `index.html` - home page with featured properties
- `luxury-villa.html`, `modern-apartment.html` - property detail pages
- `login.html`, `signup.html` - auth pages (front end only)

## Tech stack

- HTML5, CSS3, vanilla JavaScript
- Bootstrap (bundled in `lib/`)

## Source map

| Path | Role |
| :--- | :--- |
| [`index.html`](index.html) | Listing entry point |
| [`CSS/`](CSS) | Shared presentation and page-level styles |
| [`js/`](js) | Vanilla JavaScript for the property detail pages |
| [`Pictures/`](Pictures) | Photos, brand imagery and media |
| [`lib/`](lib) | Vendored Bootstrap, icons and fonts |

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```