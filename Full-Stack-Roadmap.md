# Full-Stack Upgrade Roadmap

NovaDash is currently a **Tier 1** static front-end application. Because all UI views are already built in vanilla HTML/CSS/JS, the front end does not need to be rewritten to add persistence or real user accounts.

## Progression Tiers

### Tier 1: Static Demo (Current State)
* **How it works:** Hardcoded JavaScript objects populate the dashboard metrics, alerts, and pricing cards.
* **Best for:** UI/UX portfolio showcase, front-end code samples, and fast static previews.

### Tier 2: Browser Persistence via `localStorage` (Zero Backend)
* **How it works:** Use the browser's built-in `localStorage` API inside existing JS files to store user registration details, active login sessions, and custom settings across page reloads.
* **Hosting:** Remains 100% on GitHub Pages for free.
* **Example Auth Flow:**
  ```javascript
  // On register.html submit:
  localStorage.setItem('novadash_user', JSON.stringify({ name, email }));
  window.location.href = 'dashboard.html';

  // On dashboard.html load:
  const user = JSON.parse(localStorage.getItem('novadash_user'));
  if (!user) window.location.href = 'login.html';
  ```

### Tier 3: Serverless Backend via Supabase or Firebase (Recommended)
* **How it works:** Import the Supabase JS client via CDN `<script>` tag into existing HTML pages. Replace hardcoded demo arrays with real PostgreSQL queries and real email/password authentication.
* **Hosting:** Frontend stays on **GitHub Pages**; database and auth run on **Supabase** (free tier).

### Tier 4: Custom Node.js + Express API
* **How it works:** Build a separate `server.js` REST API using JavaScript (Node.js + Express) connected to PostgreSQL or MongoDB, and call endpoints from NovaDash using `fetch()`.
* **Hosting:** Frontend on **GitHub Pages**; Node API hosted on **Render** or **Railway**.