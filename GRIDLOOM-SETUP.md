# Gridloom project notes

## Configure real business details

Edit `src/site-config.ts` before launch:

- `email`: public contact email address.
- `phoneDisplay`: the phone number shown to visitors.
- `phoneHref`: the dialable number, including country code (for example `+98...`).
- `addressFa` / `addressEn`: optional office address in each language.
- `instagramUrl` / `linkedinUrl`: full public profile URLs.
- `metrics`: leave `null` until all numbers are verified. If you have verified figures, set `projects`, `years`, and `awards`.

Empty contact fields are intentionally hidden; no fake contact details or social destinations are shown.

## Portfolio

The three existing portfolio entries are labelled as concept/sample work in both languages. Replace their names, descriptions, preview artwork, and labels only when real projects are ready to publish.

## Local preferences

The selected theme and language are saved in browser `localStorage` under `gridloom-theme` and `gridloom-language`.

## Social preview image

The branded preview image is `public/gridloom-og.png`. Once the final public domain is configured, make the `og:image` and `twitter:image` values in `index.html` absolute URLs using that domain so social platforms can fetch the image reliably.

## Build and checks

Run:

```bash
npm ci
npm run typecheck
npm run lint
npm run build
```

This environment could not complete `npm ci` because access to `registry.npmjs.org` failed with a DNS/network error (`EAI_AGAIN`). Therefore a production build and full dependency-based checks could not be run here. TypeScript/JSX syntax transpilation, CSS brace balance, and internal anchor-target checks passed.
