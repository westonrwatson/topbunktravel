# Top Bunk Travel

A one-page coming-soon site for Top Bunk Travel. Static Astro, plain CSS, and a little vanilla JavaScript for the menu, city carousel, FAQ, and forms.

## Setup

Requires Node 22.12 or newer.

```sh
npm install
cp .env.example .env
npm run dev
```

The dev server runs at [http://localhost:4321](http://localhost:4321).

## Edit the copy

All visitor-facing text is in [`src/content/site.ts`](src/content/site.ts): headlines, navigation, FAQ, form labels, and the footer.

Confirm these before launch, in that file:

- `contactEmail` (`topbunktravel@gmail.com`)
- `instagramUrl` (`https://www.instagram.com/topbunktravel/`)
- `tiktokUrl` (`https://www.tiktok.com/@topbunktravel`)

Canonical and social links use `https://topbunktravel.westonwatson.com`. Set `PUBLIC_SITE_URL` in `.env` only if the site moves, with no trailing slash.

## Form endpoints

Forms POST JSON from the browser. **Google Sheets (recommended):** follow [docs/GOOGLE_SHEETS.md](docs/GOOGLE_SHEETS.md), deploy the script, then set:

```sh
PUBLIC_FORMS_ENDPOINT=https://script.google.com/macros/s/your-id/exec
```

That writes to the `waitlist`, `waitlist survey`, and `hostels` tabs in your spreadsheet.

Alternatively, use [Formspree](https://formspree.io) URLs in `PUBLIC_TRAVELER_FORM_ENDPOINT` and `PUBLIC_HOSTEL_FORM_ENDPOINT` (leave `PUBLIC_FORMS_ENDPOINT` empty).

Restart the dev server after changing `.env`.

If an endpoint is empty, submit still validates, then shows a message that the form is not connected. A hidden `_gotcha` field is included for Formspree’s spam filter. Leave it blank.

There is a TODO in [`src/components/TravelerForm.astro`](src/components/TravelerForm.astro) where a “move up the list by inviting friends” tool can be added later.

## Photos

The pictures in `src/assets/images` are real travel frames copied into this project. Astro optimizes them at build time. Alt text is in `src/content/site.ts`.

| File | Where it appears |
| --- | --- |
| `syd-hostel.png` | Hero. Shot from the top bunk. The source is 906px wide, so a larger file will look sharper on big screens. |
| `lisbon.png` | Lisbon card. A real travel frame, not stock. |
| `porto.jpg` | Porto card. Unsplash, Dom Luís I Bridge, Andre Fonseca. |
| `seville.jpg` | Seville card. Unsplash, Plaza de España. |
| `granada.jpg` | Granada card. Unsplash, the Alhambra, Jimmy Hu. |
| `madrid.jpg` | Madrid card. Unsplash, Gran Vía, Alev Takil. |
| `barcelona.jpg` | Barcelona card. Unsplash, La Sagrada Família, Lawrence Krowdeed. |

The city cards other than Lisbon are stock photos under the [Unsplash License](https://unsplash.com/license). Swap them for your own frames when you have them. `public/og.jpg` is a 1200×630 crop of the hero for link previews. Replace it when the hero photo changes.

`src/pages/privacy.astro` is placeholder text. Replace it with a reviewed privacy policy before collecting real addresses. There is a TODO at the top of that file.

## Deploy on GitHub Pages

No GitHub Actions. `npm run deploy` builds the site and pushes `dist/` to the `gh-pages` branch. GitHub Pages serves that branch. `public/CNAME` sets the custom domain, and `public/.nojekyll` stops GitHub from running Jekyll on the build.

One-time setup in the GitHub repo:

1. **Settings → Pages → Build and deployment → Source:** choose **Deploy from a branch**, then branch `gh-pages`, folder `/ (root)`. Run `npm run deploy` once first so the branch exists.
2. **Settings → Pages → Custom domain:** `topbunktravel.westonwatson.com`, then enable **Enforce HTTPS** once the certificate is ready.
3. DNS: add a `CNAME` record for `topbunktravel` on `westonwatson.com` pointing to `westonrwatson.github.io`.

Run `npm run deploy` from your machine each time you want to publish. It reads `PUBLIC_TRAVELER_FORM_ENDPOINT` and `PUBLIC_HOSTEL_FORM_ENDPOINT` from your local `.env`, since `.env` is never committed. `PUBLIC_` values are baked in at build time, so change `.env` and re-run the deploy.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Local development |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run deploy` | Build and publish `dist/` to the `gh-pages` branch |
