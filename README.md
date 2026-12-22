# 3D portfolio

An interactive 3D portfolio website with an animated island home page, an About page with a skills timeline, a Projects page and a contact form.

Built with React, Three.js (React Three Fiber), Tailwind CSS and Vite. Based on a tutorial project from https://www.jsmastery.pro/.

## Requirements

- Node.js 20.19+ or 22.12+
- A free [EmailJS](https://www.emailjs.com/) account, for the contact form

## Install and run

```bash
git clone <your-fork-url>
cd 3d-portfolio
npm install
npm run dev      # http://localhost:3000
```

## Environment variables

The contact form sends messages through EmailJS. Create a `.env.local` file (it is not committed) with:

```
VITE_APP_EMAILJS_SERVICE_ID=
VITE_APP_EMAILJS_TEMPLATE_ID=
VITE_APP_EMAILJS_PUBLIC_KEY=
```

You find these values in your EmailJS dashboard. Set the recipient address in your EmailJS template's **To Email** field; the site itself does not send one.

## Build

```bash
npm run build    # production build in dist/
npm run preview  # serve the production build locally
```

The variables must be set when you build, because Vite writes them into the built files.

## Deploy to your own host

`dist/` is a static site, so any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages and others).

- **Build command:** `npm run build`, output folder `dist`.
- **Environment variables:** add the three variables above in your host's settings.
- **Page links:** the app uses client-side routes like `/about`. Make your host send unknown paths to `index.html`, or copy `dist/index.html` to `dist/404.html` on hosts without rewrites.
- **Subfolder hosting:** if the site lives under a path such as `https://example.com/portfolio/`, build with `npm run build -- --base=/portfolio/`.
- **Allowed domains:** if you limit allowed domains in EmailJS, add your site's domain there.

### GitHub Pages

The included workflow `.github/workflows/deploy.yml` builds and publishes on every push to `main`:

1. In your repository, open Settings, then Pages, and set Source to **GitHub Actions**.
2. Under Settings, Secrets and variables, Actions, add the three variables above as repository secrets.
3. Push to `main`, or run the workflow from the Actions tab.

The workflow builds with your repository name as the base path and adds the `404.html` copy for you.
