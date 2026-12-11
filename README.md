# Evently

A responsive event discovery website developed as part of a frontend development course at Lexicon.

![Evently – Project preview](./images/eleventy_screens.png)

# Evently

## About

Evently is an educational frontend project focused on translating a provided design brief into a responsive, accessible and maintainable website using semantic HTML and modern CSS.

This project presents a static prototype of a platform for discovering local events and activities.

## Project Objectives

- Closely reproduce the provided mobile, tablet and desktop design references
- Support viewport widths from approximately 300px to 1920px
- Apply a mobile-first development approach
- Establish a consistent design system using CSS custom properties and OKLCH
- Create responsive layouts using CSS grid and flexbox
- Prioritize semantic HTML, accessibility and maintainability
- Implement the optional design enhancements and dark mode.

## Features

- REsponsive mobile, tablet and desktop layouts
- CSS only mobile navigation
- Automatic light and dark mode, based on system settings
- 'Event filtering' with search, category and date field
- Event cards with category specific colors and 'add as favorite"-buttons
- Hover and focus states
- Optimized webP images and lazy loading
- Keyboard navigation and reduced motion if needed

## Tech stack

- HTML5: semantic
- CSS: styling, responsive layouts, interactions
- Google fontd: Inter, Poppins
- Git + GitHub: version control, feature branch workflow
- Dev environment: VS Code

No Javascript, frameworks or UI libraries are used.

## Development approach

- Mobile-first and content responsive design
- CSS Grid and Flexbox for flexible layouts
- Primitive and semantic design tokens (CSS custom properties)
- OKLCH color management
- CSS nesting for the purpose of being organized
- logical properties for layout and spacing
- Automatic theming using `prefers-color-scheme`
- Reusable and consistent class naming

Development is organized into feature branches and commits following "conventional commits". Completed branches are integrated into `main` through pull request and merge commit.

## Project structure

```text
evently/
├─ COPYRIGHT.md
├─ README.md
├─ LICENSE
├─ index.html
├─ style.css
├─ favicon.svg
├─ images/          # optimized webp images
└─ brief/           # school design brief and reference images

```

## Accessibility

Accessibility has been considered through the development process.

- Semantic HTML, logical heading hierarchy
- Descriptive accessible naming for icon-only controls
- Form labels
- Skip link for keyboard navigation
- Customize keyboard focus indicators
- Considered touch target sizes
- Validated color contrasts for both light and dark modes
- Reduced motion for users who `prefers-reduced-motion`
- Responsive layouts with no fixed page width

Accessibility testing has been made with WAVE plugin, DevTools Lighthouse, W3C HTML + CSS validation, Facet app, manual keyboard navigation, visual testing and Windows screen reader.

The website has been tested across mobile, tablet and desktop viewports, from 300 to 1920 pixels, uin both light and dark mode.

## Limitations / future implementations

Evently is a static frontend prototype built solely with HTML and CSS.

- Search and filter functions do not work
- Favorite buttons do not work
- Some buttons and links are placeholders
- Mobile navigation uses HTML `details` and `summary` elements, which do not automtically close when clicking outside (added to TODO list)
- no backend, db or authentication

## Project status

**December 3, 2026**: Core requirements + some optional design choices from provided instructions have been implemented. Future implementations would include mobile nav using the Popover API https://developer.mozilla.org/en-US/docs/Web/API/Popover_API.

## License & attribution

**Code**: My original contributions are licensed under the MIT license.

**Design & educational materials**: This project is based on an educational exercise by **Lexicon**. Designs, instructions, starter code, and assets owned by Lexicon are © Lexicon. All rights reserved. These materials are not covered by my chosen license.

See COPYRIGHT.md for details.

**Third-Party materials**: Third-party resources remain subject to their respective licenses and attribution requirements.

## Third-Party resources

### Photos

All photos used in this project are from Unsplash with the Free license. Resized and optimized for web use in WebP format.

| **Photo**          | **Source**                              |
| ------------------ | --------------------------------------- |
| Hero 'photography' | https://unsplash.com/@jakobowens1       |
| Hero 'concert'     | https://unsplash.com/@anthonydelanoix   |
| Hero 'market'      | https://unsplash.com/@danny_chen_       |
| Concert            | https://unsplash.com/@arstyy            |
| Spring market      | https://unsplash.com/@eugenivy_now      |
| Ceramics           | https://unsplash.com/@polarmermaid      |
| Theater            | https://unsplash.com/@introspectivedsgn |
| Morning run        | https://unsplash.com/@esdesignisms      |
| Drums              | https://unsplash.com/@othentikisra      |

Unsplash licensing: https://unsplash.com/license

### Fonts

Fonts linked from GOogle fonts:

- Inter - SIL Open Font License 1.1
- Poppins - SIL Open Font License 1.1

### CSS content-grid

Content-grid layout by **Kevin Powell** was included in the starter code provided by **Lexicon**. Original source is found in `style.css`.

### Icons

SVG icons used were included in the original educational material provided by **Lexicon**.
