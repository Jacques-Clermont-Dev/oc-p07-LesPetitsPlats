# Les Petits Plats

## 📸 Project Preview

A client-side recipe search application built with vanilla JavaScript (Project #7 – OpenClassrooms).  
This project focuses on algorithmic thinking, search optimization, and clear architectural separation without relying on a framework.

---

## 🖼️ Screenshots

| Home page | BarSearch | TagSearch | 
|----------|------------------|---------------|
| ![](./docs/screenshots/desktop_LesPetitsPlats.png) | ![](./docs/screenshots/desktop_LesPetitsPlats_BarSearch.png) | ![](./docs/screenshots/desktop_LesPetitsPlats_TagSearch.png) 


*(Screenshots are illustrative and may be updated as the project evolves.)*

---


## 🌍 Live Demo
👉 https://resonant-lily-3aa1a8.netlify.app/

## Overview

**Les Petits Plats** is a dynamic recipe search engine allowing users to:
- search recipes using a main search input,
- refine results using ingredient, appliance, and utensil filters,
- combine free-text search and multiple tags,
- get real-time feedback on available recipes.

The project was developed as part of the OpenClassrooms Front-End Developer curriculum and has been revisited to improve documentation and architectural clarity.

---

## Features

- Main search input with real-time filtering
- Dropdown filters:
  - Ingredients
  - Appliances
  - Utensils
- Tag-based filtering (add/remove dynamically)
- Automatic update of available filter options
- Recipe count indicator
- Graceful handling of empty results

---

## User Interface

The UI is built using semantic HTML and CSS, with JavaScript handling all interactions and rendering.

- The main search input filters recipes by:
  - recipe name
  - description
  - ingredients
- Dropdown filters display only relevant options based on the current search state
- Selected filters are displayed as removable tags

---

## Search Logic Overview

The filtering logic combines:
1. **Free-text search** (minimum 3 characters)
2. **Selected tags**

A recipe is displayed if:
- it matches *all* selected tags, and
- it matches the free-text search (if present)

The search is performed entirely on the client side.

---



## Project Structure

```
.
├── ARCHITECTURE.md
├── README.md
├── assets
│   ├── icons
│   │   ├── ClosingCross.svg
│   │   └── icon_Les_petits_plats.svg
│   └── images
│       ├── Recette01.jpg
│       ├── Recette02.jpg
│       ├── ......
│    
├── data
│   └── recipes.js
├── docs
│   └── screenshots
│       ├── desktop_LesPetitsPlats.png
│       ├── desktop_LesPetitsPlats_BarSearch.png
│       └── desktop_LesPetitsPlats_TagSearch.png
├── index.html
├── scripts
│   ├── components
│   │   └── display.js
│   ├── factory
│   │   └── cardFactory.js
│   ├── pages
│   │   └── index.js
│   └── utils
│       ├── checkAndAdd.js
│       ├── filterRecipes.js
│       ├── handleDocumentClick.js
│       ├── inputConversion.js
│       ├── normalization.js
│       ├── reconstructTagList.js
│       ├── searchEvents.js
│       ├── searchFormSubmission.js
│       ├── toggleTag.js
│       └── updateRecipesCount.js
└── style.css
```

---

## Algorithms and Performance

Two algorithmic approaches were explored during development:
- native loops (`for`, `forEach`)
- array methods (`filter`, `includes`)

The final implementation favors clarity while remaining performant for the given dataset size.

---

## Architectural Choices

- No framework or state management library
- Explicit separation of concerns (events, rendering, filtering)
- DOM-driven state for selected tags
- Use of function factories for some event handlers

Details are available in `docs/ARCHITECTURE.md`.

---

## Algorithm Comparison (Git Branches)

During development, two different filtering strategies were implemented and compared using Git branches:

- `main`: final implementation, prioritizing readability and maintainability.
- `branchNativeFunctionsOnly`: alternative implementation relying exclusively on native JavaScript loops and conditions.

Both branches share the same UI, features, and overall architecture.  
Only the internal filtering strategy differs.

This approach allowed an isolated comparison of algorithmic trade-offs without impacting the rest of the application.


---


## Limitations

- All data is loaded client-side
- No persistence of filters between page reloads
- Tags state is reconstructed from the DOM

---

## Possible Improvements

- Introduce a centralized in-memory state
- Persist search state in the URL or localStorage
- Improve accessibility for dropdown navigation
- Add unit tests for filtering logic
- Optimize DOM updates using `DocumentFragment`

---

## Installation & Usage

1. Clone the repository
2. Open `index.html` in a browser

No build step or dependency installation is required.

---

## Notes on Code Comments

The codebase contains in-line comments written during the initial development phase (in French).  
They reflect the original reasoning and have been intentionally preserved.

---

## 👤 Author

Originally submitted under an OpenClassrooms student context.

Refactored and documented by:

**Jacques Clermont**  
Front-End Developer

---
