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

## Hosting (Cloudflare Pages)

1. In Cloudflare, go to Workers & Pages, Create, Pages, Connect to Git, and pick this repository.
2. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
3. Add the three `VITE_APP_EMAILJS_*` values above as environment variables.
4. Every push to `main` deploys automatically. Add the custom domain under the project's Custom domains tab.

Routes like `/about` work without extra setup: Pages serves `index.html` for them because the site has no `404.html`.
`.nvmrc` pins Node 22 for the build, and `public/_headers` lets browsers cache the hashed assets.
