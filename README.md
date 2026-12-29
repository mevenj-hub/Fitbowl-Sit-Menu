# Fitbowl Sit Menu

Interactive bilingual (English / Arabic) online menu demo for **Fitbowl**, built for the 2027 menu makeover.

Designed as a lightweight, mobile-first single-page application (`index.html`) that replaces static multi-page PDF menus with clickable recipe cards, live meal-plan macro switching, and full RTL/LTR language support.

## Features

- **Bilingual EN / عربي Toggle:** Switches dish names, categories, ingredients, UI labels, and layout direction (`LTR` / `RTL`) instantaneously.
- **5-Plan Macro Switcher:** View verified calories, protein, carbs, and fat across all five Fitbowl meal plans:
  - Standard
  - High Protein
  - Low Carb
  - High Prot - Low Carb
  - High Carb
- **6 Organized Categories (44 Items):**
  - Salads (8)
  - Sandwiches (12)
  - Chicken (13)
  - Meat (4)
  - Fish (3)
  - Pasta (4)
- **Live Search & Filtering:** Quickly filter dishes by English/Arabic name or ingredient.
- **Clickable Recipe Detail Modal:** Tap any dish card to inspect its complete bilingual ingredient list and compare macros across all 5 plans side by side.
- **Brand Palette:** Styled with Fitbowl's Pantone palette:
  - Botanical Garden (`#12403C`) — Primary / Header
  - Sea Spray (`#727E6F`) — Accent / Active states
  - Pelican (`#C1BCAC`) — Borders & dividers
  - White Alyssum (`#EFEBE7`) — Surface background

## Live Demo (GitHub Pages)

Once GitHub Pages is enabled, the live menu is served at:
`https://<your-username>.github.io/Fitbowl-Sit-Menu/`

## Repository Structure

```text
Fitbowl-Sit-Menu/
├── index.html   # Single-file interactive menu app with embedded MENU_DATA
└── README.md    # Project documentation
