# Fitbowl Sit Menu

Bilingual (English / Arabic) interactive menu demo for **Fitbowl**, prepared for the 2027 menu makeover and hosted on GitHub Pages (`https://mevenj-hub.github.io/Fitbowl-Sit-Menu/`).

It replaces multi-page PDF menu handouts with a single-file mobile-first app (`index.html`) featuring instant **EN / عربي** RTL/LTR switching, live search, category filtering, and clickable recipe detail modals with a 5-plan macro switcher.

## What’s Included

- **44 Menu Items Across 6 Categories:**
  - Salads (8)
  - Sandwiches (12, including Fillet Steak Sandwich)
  - Chicken (13, including Chicken Curry)
  - Meat (4, with distinct rows for German Meatballs and Beef Shawarma Bowl)
  - Fish (3)
  - Pasta (4)
- **5-Plan Nutrition Switcher:** Standard, High Protein, Low Carb, High Prot - Low Carb, and High Carb (calories, protein, carbs, and fat sourced from the `fitbowl sit menu` operational sheet).
- **Bilingual UI & Ingredients:** Toggles titles, category counts, ingredient chips, labels, and `LTR` / `RTL` layout (`Plus Jakarta Sans` + `Cairo`).
- **Fitbowl Brand Palette:**
  - Botanical Garden (`#12403C`) — Header & primary badges
  - Sea Spray (`#727E6F`) — Active category state
  - Pelican (`#C1BCAC`) — Borders & dividers
  - White Alyssum (`#EFEBE7`) — Surface canvas

## Repository Structure

```text
Fitbowl-Sit-Menu/
├── index.html   # Single-file menu app with embedded MENU_DATA
└── README.md    # Repository documentation
```

## GitHub Pages Setup

1. Place `index.html` and `README.md` at the root of the `main` branch in `mevenj-hub/Fitbowl-Sit-Menu`.
2. In **Settings → Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. Wait for the `pages-build-deployment` workflow in **Actions** to finish, then hard-refresh `https://mevenj-hub.github.io/Fitbowl-Sit-Menu/` (`Ctrl + Shift + R` / `Cmd + Shift + R`).

## Updating Content & Images

- **Menu data & macros:** Edit the `MENU_DATA` array inside `index.html` and commit to `main`.
- **Dish photos (pending):** Batch-upload normalized images to `images/` (e.g., `images/<slug>.webp`), add an image field per dish in `MENU_DATA`, and render it inside the card and modal templates with a fallback so missing photos never break the layout.
