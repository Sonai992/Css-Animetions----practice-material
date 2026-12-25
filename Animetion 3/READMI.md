# CSS Animation 3

A practice project for CSS layout, hover effects, scroll animations, and glass-style navigation links.

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Implementation Highlights](#implementation-highlights)
- [Browser Support](#browser-support)

## Preview

### Main animation page

![Main animation page preview](main-animation.png)

The main page contains a responsive grid of animated color tiles and a pill-shaped glass navigation link.

### Scroll animation cards page

![Cards animation page preview](cards-animation.png)

The cards page displays responsive landscape cards with scroll-timeline entry animations and smooth hover effects.

## Features

- Responsive tile and card grids
- Hover scale animation
- Blur and opacity effects for neighboring cards
- Scroll-timeline card entrance animation
- Responsive layouts for desktop, tablet, and mobile
- Centered pill-shaped glass navigation links

## Project Structure

```text
Animetion 3/
|-- index.html
|-- style.css
|-- cards.html
|-- cards.css
|-- main-animation.png
|-- cards-animation.png
`-- READMI.md
```

## How to Run

1. Open `index.html` in a modern browser.
2. Hover over the tiles to see the animation.
3. Select **Another card css** to open `cards.html`.
4. Scroll through the cards page to view the scroll animations.

No build tools or dependencies are required.

## Implementation Highlights

- CSS Grid creates the responsive tile and card layouts.
- `:has()` applies muted effects to sibling elements.
- `animation-timeline: view()` and `animation-range` control card entrance behavior.
- `backdrop-filter` creates the glass-style navigation links.
- Transitions provide smooth hover, blur, opacity, and scale changes.

## Browser Support

Use a current version of Chrome, Edge, Firefox, or Safari. Scroll-timeline and `:has()` support may vary in older browser versions.
