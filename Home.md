# NovaDash Wiki

**NovaDash** is a front-end SaaS operations control panel built from scratch using vanilla HTML5, CSS3, and ES6+ JavaScript. It unifies three core operational views—billing/MRR, product usage analytics, and infrastructure health—into a single morning briefing interface.

* **Live Deployment:** [https://asher-1971.github.io/NovaDash](https://asher-1971.github.io/NovaDash)
* **Source Repository:** [https://github.com/Asher-1971/NovaDash](https://github.com/Asher-1971/NovaDash)

## Core Tech Stack

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Markup** | Semantic HTML5 | Accessible landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`), ARIA live regions, skip-to-content navigation |
| **Styling** | Vanilla CSS3 | Custom properties, responsive grid/flexbox layouts, dark-mode operational UI |
| **Logic & State** | Vanilla JavaScript | Client-side DOM hydration, interactive pricing cycle toggle, demo dashboard rendering |
| **Typography** | Schibsted Grotesk & IBM Plex Mono | Self-hosted `.woff2` font files (OFL license) |
| **Iconography** | Lucide Icons | Lightweight vector UI icons (ISC license) |
| **Hosting** | GitHub Pages | Static branch deployment from `main` (`/root`) |

## Local Development

Because NovaDash uses zero build tools, bundlers, or package managers, no `npm install` step is required:

1. Clone the repository:
   ```bash
   git clone [https://github.com/Asher-1971/NovaDash.git](https://github.com/Asher-1971/NovaDash.git)