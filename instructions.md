# Online Gaming Website – Full Frontend Build

## Project Title
NexaPlay Studios – Vortex Arena Official Website

---

## Context

NexaPlay Studios is an indie game studio that has just launched a browser-based multiplayer action game called **Vortex Arena**. They need a four-page marketing website to attract new players, display leaderboard rankings, and let fans get in touch with the team.

You are building the complete frontend of this website using only HTML, CSS, and vanilla JavaScript. No frameworks, no CDNs, no backend. The site must look and feel like a professional gaming brand website.

---

## Software Stack

- HTML5 (semantic elements required)
- CSS3 (single external file: `styles.css`)
- Vanilla JavaScript ES6+ (single external file: `main.js`)
- No frameworks, no libraries, no CDN links

---

## Assets Provided

The following files are included in the `resources` folder:

| File | Purpose |
|---|---|
| `brand_kit.pdf` | Brand colors, font name, logo rules |
| `NexaPlay_Font.ttf` | Custom display font to load via @font-face |

The following file is included in the `data` folder:

| File | Purpose |
|---|---|
| `reference_image.png` | Visual style guide for the hero section layout |

---

## Pages to Produce

### 1. Home Page – `index.html`
- A full-width hero section with an animated background
- The hero background animation must use CSS keyframes only
- A section titled "Why Vortex Arena" with three feature cards
- Each feature card has an icon (inline SVG), a heading, and a short paragraph
- A call-to-action button labeled "Play Now" centered below the feature cards
- The button has a color that matches the primary brand color from `brand_kit.pdf`

### 2. Games Page – `games.html`
- A section heading: "Game Modes"
- Six game mode cards displayed in a CSS grid with three columns on desktop
- Each card contains a mode name, a short one-sentence description, and a "Learn More" link
- The grid collapses to two columns at 768px and one column at 375px
- Mode names: Solo Survival, Team Clash, Speed Run, Battle Royale, Capture Zone, Ghost Hunt

### 3. Leaderboard Page – `leaderboard.html`
- A section heading: "Top Players"
- A table with exactly 10 rows of fictional player data
- Table columns: Rank, Username, Score, Games Played, Win Rate
- The table header row has a background color that matches the secondary brand color from `brand_kit.pdf`
- Each row highlights on hover using a CSS rule

### 4. Contact Page – `contact.html`
- A section heading: "Get In Touch"
- A form with four fields: Name, Email, Subject, Message
- Each field has a visible label above the input
- The Name field is required
- The Email field is required and must validate to a standard email format
- The Message field is required and must contain at least 20 characters
- Validation runs on the submit button click using JavaScript in `main.js`
- If any field fails validation, a red error message appears below that field
- If all fields pass validation, the form is hidden and a success message reading "Thanks for reaching out! We will reply within 24 hours." appears in the same section

---

## Shared Components

### Header
- Present on all four pages with identical HTML and styling
- Contains the site logo on the left (text-based SVG using brand colors)
- Contains navigation links on the right: Home, Games, Leaderboard, Contact
- Each link is underlined on hover using a CSS transition of 0.2 seconds
- The active page link is visually distinct from the others (different color or underline)
- On screens narrower than 768px the navigation links are hidden
- A hamburger icon (three horizontal lines using inline SVG) replaces the navigation links on mobile
- Clicking the hamburger icon shows the navigation links in a vertical dropdown
- Clicking the hamburger icon a second time hides the dropdown
- The hamburger icon must be implemented in `main.js` using an event listener

### Footer
- Present on all four pages with identical HTML and styling
- Contains the copyright line: "© 2025 NexaPlay Studios. All rights reserved."
- Contains three social icon links: Twitter, Discord, YouTube
- Social icons must be inline SVG; no external icon library or CDN link is allowed
- Icon links open in a new browser tab using `target="_blank"`

---

## Visual Design Rules

- The background color of every page is the dark background color from `brand_kit.pdf`
- The body text color is the light text color from `brand_kit.pdf`
- The custom font from `NexaPlay_Font.ttf` is applied to all heading elements using `@font-face`
- The scrollbar is styled using `::webkit-scrollbar` to match the dark theme
- No inline styles are used in any HTML file except for values that are set dynamically by `main.js`

---

## Responsive Breakpoints

| Breakpoint | Width | Layout Change |
|---|---|---|
| Desktop | 1280px and above | Three-column game grid, horizontal nav |
| Tablet | 768px | Two-column game grid, hamburger menu |
| Mobile | 375px | One-column game grid, hamburger menu |

---

## Code Quality Rules

- All HTML files must use semantic elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- No duplicate `id` attributes across any single HTML file
- The `<title>` tag of each page must match the page name (e.g., "NexaPlay – Games")
- `styles.css` must not contain any `!important` declarations
- `main.js` must not produce any errors or warnings in the Chrome DevTools console when the site loads

---

## Delivery Folder Structure

The seller must deliver a single ZIP file named `nexaplay_website.zip`. When extracted, the folder structure must exactly match the layout below.

```
nexaplay_website/
  index.html
  games.html
  leaderboard.html
  contact.html
  styles.css
  main.js
  assets/
    (any images or SVG files referenced in HTML)
```

---

## Documentation

The seller must include a `README.txt` file inside `nexaplay_website/` that describes:
- How to open the site locally (which file to open first)
- Which browser the site was tested on
- Any known limitations or browser-specific notes

---

## Scope Boundaries

The following items are out of scope and must not be included:

- Backend, server, or database of any kind
- Login, authentication, or user sessions
- Any JavaScript framework (React, Vue, Angular, Svelte)
- Any CSS framework (Bootstrap, Tailwind, Bulma)
- External CDN links for fonts, icons, or scripts
- Video files or auto-playing audio
- Cookie banners or GDPR notices
- Payment or e-commerce elements

---

## Acceptance Gates

The delivery is accepted only when all conditions below are true at the same time:

1. The ZIP file named `nexaplay_website.zip` is present in the delivery.
2. Extracting the ZIP produces the folder structure defined above without errors.
3. Opening `index.html` in Chrome shows no console errors.
4. All four pages load and display correctly at 1280px viewport width.
5. The hamburger menu opens on click at 375px viewport width.
6. The hamburger menu closes on a second click at 375px viewport width.
7. Submitting the contact form with an empty Name field shows a red error below the Name input.
8. Submitting the contact form with all valid fields shows the success message and hides the form.
9. The leaderboard table contains exactly 10 data rows.
10. The custom font from `NexaPlay_Font.ttf` renders visibly on all heading elements.
