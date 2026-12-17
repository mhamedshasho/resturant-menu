# Sufra — Interactive Restaurant Menu

A responsive, Arabic-first restaurant menu built as a single-page HTML project.

## Run

Open `index.html` in a modern browser. No build step, package manager, backend, or API key is required.

## Features

- Arabic and English interface with RTL/LTR switching
- Responsive layout for mobile, tablet, and desktop
- Real food photography from Unsplash
- Menu categories, live search, dietary filter, availability filter, and sorting
- Dish details with size, extras, quantity, and notes
- Favorites and cart persisted with `localStorage`
- Light and dark themes
- Demo checkout only; no order is transmitted

## Edit the menu

Open `index.html` and find the `MENU DATA` section near the beginning of the script. Each dish is one object in the `DISHES` array. Update its Arabic/English name and description, category, price, availability, rating, preparation time, badge, and `image` URL.

Categories are defined in `CATEGORIES`. Interface labels are grouped in the `TEXT` translation object.

## Photography and connectivity

Dish photos and Google Fonts are loaded from external URLs, so those assets require an internet connection. The menu interface and interactions run locally in the browser. If an image URL stops working, replace it in the corresponding dish entry.

## Storage

Favorites, cart contents, and theme preference are stored in the browser's `localStorage`. Clearing site data resets them.

## Project structure

```
.
├── index.html
└── README.md
```

