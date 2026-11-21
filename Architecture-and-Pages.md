# Architecture & Site Map

NovaDash is structured as a multi-page static web application with a root landing page and seven subpages housed inside `/pages`.

## Directory Structure

```text
NovaDash/
├── index.html                  # Main marketing & product overview landing page
├── assets/
│   ├── css/                    # Global stylesheets, tokens, layout, and component rules
│   ├── fonts/                  # Self-hosted Schibsted Grotesk & IBM Plex Mono (.woff2)
│   ├── images/
│   │   └── favicon.svg         # Brand vector favicon
│   └── js/                     # Client-side data models, UI hydration, and interactions
└── pages/
    ├── dashboard.html          # Main operational overview (MRR, alerts, system status)
    ├── analytics.html          # Deep-dive revenue and product usage metrics
    ├── pricing.html            # Full tier breakdown and plan comparison table
    ├── settings.html           # Workspace, profile, and notification preferences
    ├── login.html              # User sign-in interface
    ├── register.html           # New account / free trial signup flow
    └── forgot-password.html    # Password recovery flow
```

## Page Breakdown

| Page | Path | Purpose & Key Components |
| :--- | :--- | :--- |
| **Landing Page** | `index.html` | Hero banner (*"Know what needs you before coffee"*), embedded live dashboard preview widget, 3-pillar feature grid, customer testimonials, interactive Monthly/Annual pricing toggle, and conversion CTAs. |
| **Dashboard** | `pages/dashboard.html` | Core app shell displaying **Needs Attention** alerts, 12-month Monthly Recurring Revenue (MRR) trends, active usage metrics, and infrastructure latency signals. |
| **Analytics** | `pages/analytics.html` | Granular breakdown of user engagement, cohort retention, and revenue performance over time. |
| **Pricing** | `pages/pricing.html` | Detailed plan tiers (Starter, Growth, Scale) with feature matrices and billing cycle switching. |
| **Settings** | `pages/settings.html` | Account configuration, workspace controls, and alert threshold preferences. |
| **Sign In** | `pages/login.html` | Email/password authentication form with links to account creation and password reset. |
| **Register** | `pages/register.html` | Onboarding form to start a free Starter plan trial. |
| **Reset Password** | `pages/forgot-password.html` | Email recovery prompt for locked-out accounts. |

## Client-Side Rendering Pattern

Several sections on `index.html` (the hero preview feed, feature cards, customer quotes, and pricing cards) ship as lightweight semantic shells in HTML and are populated dynamically via JavaScript on `DOMContentLoaded`. This keeps repetitive card markup DRY and allows the pricing toggle to recalculate monthly vs. annual figures without reloading the page.