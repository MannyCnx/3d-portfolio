# Manny Tetopata, 3D portfolio

(Original tutorial project from: https://www.jsmastery.pro/)

Built with React, Three.js (React Three Fiber), Tailwind CSS and Vite.

## Run it locally

Needs Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build in dist/
npm run preview  # serve the production build
```

The contact form uses EmailJS. Put these in a `.env.local` file (not committed):

```
VITE_APP_EMAILJS_SERVICE_ID=...
VITE_APP_EMAILJS_TEMPLATE_ID=...
VITE_APP_EMAILJS_PUBLIC_KEY=...
```

## Hosting (GitHub Pages)

The site deploys to https://mannycnx.github.io/3d-portfolio/ with `.github/workflows/deploy.yml`.
Every push to `main` builds and publishes it. You can also run the workflow by hand from the Actions tab.

- One-time setup: Settings, Pages, Source: **GitHub Actions**.
- Contact form: add `VITE_APP_EMAILJS_SERVICE_ID`, `VITE_APP_EMAILJS_TEMPLATE_ID` and `VITE_APP_EMAILJS_PUBLIC_KEY` under Settings, Secrets and variables, Actions.
- The build uses `--base=/3d-portfolio/`. With a custom domain, change that to `--base=/`.
- `404.html` is a copy of `index.html`, so links like `/about` open the right page.
