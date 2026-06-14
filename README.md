# Capitec Bank (UI Prototype)

A simple front-end banking UI prototype built with **HTML** and **CSS**.

## Project Structure

- `Capitec Bank/home.html` — Main webpage (layout, banner, notice, service cards, sign-in button, bottom navigation)
- `Capitec Bank/style.css` — Styling + responsive breakpoints
- `Capitec Bank/hellow.png` — Banner image used on the homepage
- `TODO.md` — Notes on responsive/manual testing (optional)

## Features

- Mobile-responsive layout using CSS media queries
- Banner section with image and pagination dots
- Notice panel for announcements/maintenance text
- Services grid (icons + labels)
- Full-width “Sign In” button
- Fixed bottom navigation with a central “scan to pay” floating button

## How to Run

Because this is a static front-end project, you can run it by opening the HTML file in a browser:

1. Go to: `Capitec Bank/home.html`
2. Double-click to open in your browser

> Tip: If you prefer running via a local server, you can use any static server tool (e.g., VS Code Live Server), but it’s not required.

## Customization

### Banner image
- Replace `Capitec Bank/hellow.png`
- Or update the `<img src="hellow.png" ...>` reference in `Capitec Bank/home.html`

### Services
Edit the cards inside the `.services` container in `Capitec Bank/home.html`.

### Styling / Breakpoints
Responsive behavior is implemented in `Capitec Bank/style.css`:
- `@media (max-width: 480px)`
- `@media (min-width: 481px) and (max-width: 768px)`

## Technologies

- HTML5
- CSS3
- Font Awesome (via CDN)

