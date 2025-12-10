# Copilot Instructions for Flowers Website

## Project Overview
A static HTML/CSS marketing website for a flower business (GDG Task4). Single-page layout with header navigation, hero section, and product/services showcase.

## Architecture & Key Files

**Core Files:**
- `index.html` - Main page structure (header nav, hero, collections, services sections)
- `style.css` - Centralized styling with CSS variables for theming
- `icons/fontawesome-free-6.7.2-web/` - Font Awesome icon library (CSS + webfonts)
- `images/` - Background images and product photos

## Design System & Patterns

**CSS Variables (defined in `:root`):**
```css
--main-color: #E32C89        /* Primary brand pink */
--second-color: #F9E4E3      /* Light cream/secondary */
--text-color: #EEEFEE        /* Light text for dark backgrounds */
```
Always use these variables for colors, never hardcode hex values.

**Typography:**
- Headings: "Caveat" or "Nunito" (serif fallback)
- Body text: "Nunito" (sans-serif)
- All nav links: `text-transform: uppercase` + hover underline effect via `::after` pseudo-element

**Layout Patterns:**
- Flexbox-based layout (no Grid)
- Width calculations: `calc((100% - gap) / divisions)` for equal distribution
  - `.collections` = 2/3 width, `.services` = 1/3 width with 20px gap
- Hero section (`header .head`): centered text stacked vertically

## Common Tasks

**Adding navigation links:** Update `nav ul` in HTML; styling auto-inherits from `nav ul li a` selector.

**Adjusting color scheme:** Modify `:root` variables (lines 6-9); all elements will update automatically.

**Adding icons:** Use Font Awesome via `<i class="fa-solid fa-{icon-name}"></i>` (e.g., `fa-bag-shopping`).

**Creating product cards:** Use `.collections` pattern (image + info in flex container); maintain 2/3 width ratio.

## Important Conventions

- **No responsive breakpoints defined** – website is fixed desktop layout
- **Hardcoded height:** `header { height: 700px }` with background image
- **Navigation active state:** First nav item (`li:first-child`) always has underline; others activate on hover
- **Product pricing layout:** `<span>$X.XX</span>` placed before action buttons

## External Dependencies

- Google Fonts: Caveat, Nunito, Poppins, Raleway, etc. (loaded via `<link>`)
- Font Awesome 6.7.2: bundled locally in `icons/` directory
- Background images: expected in `./images/` folder (e.g., `background.png`, `fl.PNG`)

---

**Last updated:** December 2025 | **Scope:** Static marketing site (no build tools, no JavaScript)
