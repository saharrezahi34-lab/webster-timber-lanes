# Webster Timber Lanes — Concept Website

A responsive, multi-page front-end concept website for Webster Timber Lanes in Abington, Massachusetts, developed based on the supplied project brief.

## Run Locally

Open `index.html` in a modern web browser, or run the project using any static local web server.

No build process, package manager, backend, payment service, or API is required.

Google Fonts and the Google Maps embed are the external resources used by the website.

## Website Pages

- Home — `index.html`
- Go Bowling — `go-bowling.html`
- Candlepin 101 — `candlepin-101.html`
- Parties & Events — `parties-events.html`
- Leagues & Tournaments — `leagues-tournaments.html`
- Luci’s Pizza Bar — `lucis-pizza-bar.html`
- Pro Shop — `pro-shop.html`
- Visit & Contact — `visit-contact.html`
- Custom 404 Page — `404.html`

## Features

- Responsive navigation with desktop and mobile layouts.
- Lane booking request form with date and time constraints, lane selection, and an unconfirmed rate estimate.
- Interactive candlepin scoring interface with running score calculations and print styling.
- Four-step party inquiry form with `?type=` preselection.
- League filters by group and day, plus youth age validation.
- Open-now status and current-day highlighting using the `America/New_York` time zone.
- Accessible navigation, skip links, labelled form controls, and reduced-motion support.
- Consistent page layouts, shared visual styling, and responsive components.
- Real photographs integrated throughout the website using the project's local image assets.

## Project Data

Business information and operating hours: `data/business.js`

Rate information: `data/rates.js`

Event types: `data/events.js`

League information and season details: `data/leagues.js`

## Resolution of the Original 15 Problems

1. Combined the split information architecture into one consistent website navigation.
2. Standardized the brand as Webster Timber Lanes, with Luci’s Pizza Bar as the sub-brand and a dynamic current-year footer.
3. Connected booking calls to action to the lane request form.
4. Corrected the map embed and directions destination to the same Webster Timber Lanes coordinates.
5. Added shared business hours, Massachusetts-time open-now status, and current-day highlighting.
6. Added a rate estimate interface for per-person and per-lane calculations without inventing confirmed prices.
7. Created a dedicated Parties & Events page.
8. Added navigation destinations for bowling bags, youth leagues, and other website sections.
9. Reworked the history summary using the supplied Worcester and Bowl-Mor historical information.
10. Rewrote website copy and reviewed spelling and consistency.
11. Integrated real photographs into website pages and image sections using local WebP assets.
12. Added unique page titles and meta descriptions across the website.
13. Added a browser-based contact form.
14. Removed the empty “The Present” section and replaced it with a concise history summary.
15. Added Candlepin 101 rules and an interactive score-entry feature.

## Photography

Website photographs are stored in the `assets/images/` directory and integrated into the relevant website sections.

Image credits, photographer information, and source-page references are documented in `CREDITS.md`.

## Design and Responsive Improvements

The website uses a consistent visual system based on the supplied brand palette:

- Lane Wood: `#B5651D`
- Neon Teal: `#12B5B0`
- Cream: `#FFF8EC`
- Midnight Navy: `#1C2333`
- Cherry Red: `#D7263D`

The design includes refined navigation, responsive menus, improved spacing, typography, buttons, cards, forms, section hierarchy, and restrained animations.

## Technical Scope

This is a static front-end concept website. Forms operate in the browser and do not submit information to a production backend.

Business rates, operating hours, league schedules, season dates, email details, and event information are presented as concept information where they have not been independently confirmed.

The project does not claim to provide production booking, payment processing, or backend services.

## Testing and Deployment

The website is intended for static hosting.

Live Lighthouse performance reports, W3C validation results, and browser-based testing are separate verification activities and should be reported only after they have been performed on the deployed website.