# Leon

A minimal responsive one-page agency template built with pure HTML and CSS.

## Overview

Leon is a static creative-agency template ("Leon - Super Creative & Minimal Agency Web Template"). It is a single-page layout with a hero, feature highlights, services, portfolio placeholders, about, and contact sections. The styling is entirely hand-written CSS with custom properties, transitions, hover effects, and responsive breakpoints.

The repository is a front-end practice/template project. The copy includes placeholder lines and should be rewritten before any real use.

## Features

- **Hero / landing:** "Hello There" headline with a feature ticket and background artwork.
- **Feature highlights:** three introductory blocks ("Tell us your idea", "We'll do all the work", and a third demo line).
- **Services:** three service cards for web design, UI & UX, and web development.
- **Portfolio:** three placeholder project cards.
- **About:** image and supporting text.
- **Contact:** contact prompt with an email link and footer.
- **Responsive styling:** CSS variables, media queries, and hover/transition effects.

The email link and portfolio items are placeholders; there is no backend or form processing.

## Tech stack

- HTML5, CSS3
- Google Fonts: Poppins and Work Sans (imported in `CSS/style.css`)
- Font Awesome from cdnjs (the page includes several Font Awesome stylesheet versions)
- No JavaScript framework, build tools, or package manager

## Project structure

```text
leon/
|-- index.html          Single-page layout
|-- CSS/
|   |-- style.css       Custom styles, variables, and responsive rules
|   `-- normalise.css   CSS reset
|-- Images/             Hero, services, portfolio, and about imagery
`-- README.md
```

## Getting started

1. Open `index.html` in a modern browser with an internet connection so the Google Fonts and Font Awesome icons can load.
2. Resize the window to test the responsive layout.
3. Replace the demo headings, placeholder copy, email address, and images.

No install or build command is required.

## Customization

- Edit text and sections in `index.html`.
- Change theme colors and spacing in the `:root` variables and rules in `CSS/style.css`.
- Replace files in `Images/` and update image paths in `index.html`.
- Remove duplicate Font Awesome stylesheet links if only one version is needed.

## License

No license file is included. This repository is a front-end practice/template project with demo branding, copy, and third-party assets. Any material derived from a tutorial or third-party template, as well as bundled libraries, fonts, icons, and images, remains subject to its original terms.
