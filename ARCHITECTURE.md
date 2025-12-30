# Architecture – Les Petits Plats

## Global Overview

This application follows a modular vanilla JavaScript architecture.  
Responsibilities are clearly separated across entry points, rendering components, utilities, and factories.

The system is entirely event-driven and runs on the client side.

---

## Entry Point

**`scripts/pages/index.js`**

Responsibilities:
- Initial rendering of recipes
- Event binding (search input, dropdowns, document click)
- Delegation to specialized modules

No business logic is implemented directly in this file.

---

## Execution Flow

### Initialization

1. Render all recipes
2. Update recipe count
3. Register event listeners

---

### Main Search Flow

1. User types in the main search input
2. `handleSearchInput()` normalizes and escapes the input
3. Active tags are reconstructed from the DOM
4. `filterRecipes()` is called
5. Filtered recipes are rendered
6. Recipe count is updated

---

### Tag-Based Search Flow

- Tags are created via:
  - dropdown selection
  - exact matches on Enter or search icon click
- When a tag changes:
  - the tag list is re-rendered
  - recipes are recalculated and re-rendered

---

## Module Responsibilities

### Pages
- **index.js**: application bootstrap and event registration

### Components
- **display.js**: all DOM rendering (recipes, tags, dropdown suggestions)

### Factory
- **cardFactory.js**: creation of recipe card HTML

### Utilities
- Filtering, normalization, input sanitization, DOM state reconstruction, and event helpers

---

## Event Handling Strategy

Some event handlers are implemented using **handler factories**.

Example:
- `displaySuggestions()` is executed during initialization
- It returns the actual callback used on click events

This pattern allows handler configuration and avoids repeated setup logic.

---

## State Management and Source of Truth

The application does not use a centralized state object.

Selected tags are considered part of the UI state and are:
- rendered in the DOM
- reconstructed when needed using `getTagList()`

This approach favors simplicity and UI consistency in a vanilla JavaScript context.

---

## Rendering Strategy

- The DOM is cleared and rebuilt when the recipe list changes
- Rendering is centralized in `display.js`
- Card creation is delegated to a factory function

---

## Data Flow Summary

```
User Interaction
   ↓
Event Handler
   ↓
Normalization / Tag Reconstruction
   ↓
Filtering Logic
   ↓
Rendering
```

---

## Design Decisions

- Avoid framework abstraction to focus on algorithmic reasoning
- Prioritize readability over micro-optimizations
- Keep rendering logic centralized
- Favor explicit data flow over implicit side effects

---

## Limitations and Trade-offs

- DOM reads are used to reconstruct state
- Filtering may be recalculated more than once per interaction
- No persistence across reloads

These trade-offs are acceptable within the scope of the project.

---
## Note on alternative implementations:

An alternative filtering strategy is available in the `branchNativeFunctionsOnly` Git branch.
The architectural structure remains identical; only the internal filtering logic differs.

---

## Possible Improvements

- Introduce a centralized state object
- Reduce DOM reads
- Improve performance on very large datasets
- Add test coverage for core logic
