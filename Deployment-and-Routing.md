# Deployment & GitHub Pages Rules

NovaDash is hosted on **GitHub Pages** under a repository subpath (`/NovaDash/`), which introduces specific rules for asset paths and form behavior.

## GitHub Pages Configuration

1. Repository visibility is set to **Public**.
2. In **Settings → Pages**, **Source** is set to **Deploy from a branch**.
3. Branch is configured to **`main`** with folder **`/ (root)`**.
4. Live URL resolves to `https://asher-1971.github.io/NovaDash/`.

## Critical Path & Routing Rules

Because the site lives at `/NovaDash/` rather than a root domain (`/`), **never start internal links or asset paths with a leading slash `/`**.

| Context | Correct Relative Path | Broken Root-Relative Path |
| :--- | :--- | :--- |
| From `index.html` to a subpage | `href="pages/dashboard.html"` | `href="/pages/dashboard.html"` *(404)* |
| From `index.html` to an asset | `src="assets/js/main.js"` | `src="/assets/js/main.js"` *(404)* |
| From `pages/login.html` to home | `href="../index.html"` | `href="/index.html"` *(404)* |
| From `pages/login.html` to sibling page | `href="dashboard.html"` | `href="/pages/dashboard.html"` *(404)* |
| From `pages/login.html` to an asset | `href="../assets/css/style.css"` | `href="/assets/css/style.css"` *(404)* |

## Static Form Handling (`405 Not Allowed` Prevention)

GitHub Pages only serves static files and rejects HTTP `POST` requests with a `405 Not Allowed` error. Every `<form>` across `login.html`, `register.html`, `forgot-password.html`, and `settings.html` must intercept submission in JavaScript:

```javascript
form.addEventListener('submit', (event) => {
  event.preventDefault();
  // Validate inputs or save state, then redirect using a relative path:
  window.location.href = 'dashboard.html';
});
```

## Maintenance Checklist

* **Header Navigation:** Ensure duplicate mobile/desktop `Sign in` links are hidden via CSS (`display: none`) at inactive breakpoints so keyboard `Tab` navigation does not hit duplicate links.
* **Radio Accessibility:** Ensure custom Monthly/Annual billing toggle spans expose `role="radio"` and `aria-checked="true|false"` when hydrated by JavaScript.
* **Social Previews:** Keep Open Graph meta tags (`og:title`, `og:description`, `og:image`) updated in `<head>` for link embeds.