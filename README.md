# Tahir Academy Trust website

The public website for **Tahir Academy Trust** (Registered Charity No. 1198539): weekend
Islamic education in Enfield and Hertford, prayer services in Cheshunt, recruitment, the
masjid fundraising campaign, and contact details.

It is a single-page static site: plain HTML, CSS built with Tailwind, and a little vanilla
JavaScript. There is no server-side code and no database. It is hosted on **Render**, and
**every push to the `master` branch on GitHub publishes straight to the live site.**

---

## Quick reference: where to change things

| I want to change… | Edit this |
| --- | --- |
| A course: name, tags, description, photo, order | `COURSES` near the top of `assets/js/site.js` |
| A branch: venue, address, days, times, "coming soon" | `LOCATIONS` in `assets/js/site.js` |
| A prayer service: name, timings, description, order | `SERVICES` in `assets/js/site.js` |
| Any other wording on the page | `index.html` |
| The contact / enrol / apply Google Form link | `index.html` (it appears in **6 places**; replace all of them) |
| The phone number or email address | `index.html` (each appears in several places; search for `07904 873979` or `info@`) |
| Colours, fonts, spacing, corner rounding | `src/styles/tokens.css` (the only place raw design values live) |
| How a kind of element looks (buttons, cards…) | `src/styles/components.css` |
| The browser tab icon | `favicon.ico` and `assets/img/favicon-192.png` (see [Icons](#icons-and-link-preview-image)) |

Adding a fifth course or another branch is a matter of copying one entry in the relevant list
in `site.js` and editing it; the page builds the cards from those lists automatically.

After editing, check it locally (below), then publish.

---

## Working on the site

You need [Node.js](https://nodejs.org) (built and tested with version 22). Then, once, in
this folder:

```bash
npm install
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Runs the site at http://localhost:3000 and rebuilds the CSS whenever you save. **Use this while editing.** |
| `npm run serve` | Runs the site at http://localhost:3000 without watching for changes (falls back to 3001 or 3002 if 3000 is busy). |
| `npm run build:css` | Rebuilds `assets/css/site.css` (minified). Run this if you change any styles or Tailwind classes. |
| `npm run build:dist` | Builds exactly what Render will publish, into `dist/`. |
| `npm run serve:dist` | Runs the built `dist/` at http://localhost:3100, so you can check the real thing before publishing. |
| `npm run images` | Regenerates the web-sized images from the full-size originals (see [Images](#images-and-video)). |
| `node scripts/optimise-video.js` | Re-compresses the background videos from their originals. |

`assets/css/site.css` is generated. Don't edit it by hand; edit the files in `src/styles/`
or the Tailwind classes in `index.html`, then run `npm run build:css`.

**Always run `npm run build:css` before committing.** `npm run dev` (and plain `npm run css`)
write an *unminified* `site.css`, which turns a one-line style change into a diff thousands
of lines long. Render rebuilds the CSS itself, so the live site is fine either way; this is
about keeping the repository's history readable.

---

## Publishing changes

1. Check the build: `npm run build:dist`, then `npm run serve:dist` and look at
   http://localhost:3100. The build log ends with `[build-dist] wrote N files to dist/`.
2. Commit and push to `master`:
   ```bash
   git push origin master
   ```
3. Render picks up the push and redeploys automatically, usually within a few minutes.

**Render settings** (these must stay as they are; `render.yaml` records the same values):

- Build command: `npm install; npm run build:dist`
- Publish directory: `dist`

Two things not to do:

- **Don't use `npm run build` as Render's build command.** It regenerates images first, and
  that needs the full-size originals, which are deliberately not in the repository, so it
  fails on Render.
- **Don't publish the project root instead of `dist/`.** That would make `src/`,
  `scripts/`, `package.json` and so on publicly downloadable. `dist/` only ever contains
  `index.html`, `favicon.ico` and `assets/` (minus the originals and credit files).

Browsers hold on to the tab icon and sometimes the CSS for a while after a deploy. If a
change doesn't appear, try a hard refresh (Ctrl+Shift+R) or a private window.

---

## Project layout

```
index.html                 the whole page
favicon.ico                browser tab icon (served from the site root)
assets/
  css/site.css             compiled CSS (generated: don't edit)
  js/site.js               page content lists + behaviour (videos, menu, sticky bar)
  js/motion.js             scroll-in animations and counters
  img/                     web-sized images, icons, link-preview image
  img/_originals/          full-size image masters (NOT in git, see below)
  video/                   compressed background videos + poster frames
  video/_originals/        full-size video masters (NOT in git)
  PEXELS-CREDITS.md        image/video credits (not published)
src/
  input.css                Tailwind entry point
  styles/tokens.css        design tokens: every colour, size and spacing value
  styles/base.css          element defaults
  styles/components.css    buttons, cards, glass panels, menu, footer…
  styles/motion.css        animation styles, including reduced-motion support
scripts/                   build, image/video optimisation and local servers
tailwind.config.js         maps Tailwind utilities onto the tokens; no raw values
render.yaml                Render build settings
.claude/launch.json        local preview config used by Claude Code
```

---

## Images and video

**The full-size originals live only on the computer this site was built on**, in
`assets/img/_originals/` and `assets/video/_originals/`. They are excluded from git (they're
large, and must never be published), so they are **not** backed up by GitHub. Keep a copy
somewhere safe. The web-sized versions in `assets/img/` and `assets/video/` are in git, so the
live site doesn't depend on the originals, but you need them to regenerate or re-crop anything.

To add or replace an image:

1. Put the full-size file in `assets/img/_originals/`, named after the image
   (e.g. `course-maktab.jpg`).
2. Add it to the `PLAN` list in `scripts/optimise-images.js` with the widths you need.
   Course-card photos must be named `course-<something>` and use widths `[560, 1120]`.
3. Run `npm run images`. It writes `.webp` and `.jpg` versions at each width.

The script never enlarges an image: any width bigger than the original is silently skipped.
Remove images from `PLAN` when they're no longer used, or the script will recreate them.

### Icons and link-preview image

- **Tab icon:** `favicon.ico` (16, 32 and 48px) and `assets/img/favicon-192.png` are cut from
  the crest (`assets/img/_originals/logo.jpg`) with the white background removed, so the
  crest doesn't sit in a white square on dark-mode tabs. The iPhone home-screen icon
  (`logo-192.jpg`) keeps its white background because iOS turns transparency black.
- **Link-preview image:** `assets/img/og-image.jpg` (1200×630, deep green with the crest) is
  what WhatsApp, Facebook and others should show when the site is shared. Its tagline says
  "Islamic education in Enfield & Hertford"; **recreate it when the Cheshunt branch opens.**

Both were made with one-off scripts that aren't kept in this repository.

---

## Forms

There is no contact form on the site itself. Every "Enrol now", "Enrol for this term",
"Apply now" and "Open the contact form" button opens the trust's **Google Form** in a new
tab, and responses go to whichever Google account owns that form.

When changing the link, use the form's **share link** (ending `/viewform`), never the editor
address in your browser bar (ending `/edit`): that one needs the owner's login and would be
broken for visitors.

---

## Outstanding work

- **Link previews aren't switched on yet.** The site is moving from its Render address to a
  new domain, and preview tags need the site's full public address, so they've been held
  back until that address is known. When it is, add these to the `<head>` of `index.html`
  (replacing `https://NEW-DOMAIN`):
  ```html
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://NEW-DOMAIN/">
  <meta property="og:title" content="Tahir Academy Trust — Islamic education in Enfield &amp; Hertford">
  <meta property="og:description" content="(same text as the page's meta description)">
  <meta property="og:image" content="https://NEW-DOMAIN/assets/img/og-image.jpg">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta name="twitter:card" content="summary_large_image">
  ```
  Facebook's Sharing Debugger can then refresh any previews it has already saved.
- **Moving to the new domain.** The domain is connected in Render's dashboard (Settings →
  Custom Domains) and at the domain's registrar. Note that **tahiracademytrust.org currently
  runs the trust's old Wix site**; pointing it at Render takes the Wix site offline.

---

## Security note

The GitHub repository is **private** and should stay that way for now. An old API key from
the tool the site was originally imported from was once committed (in an early commit,
`435738f`) and is still in the git history even though the file has since been deleted.
Before this repository is ever made public, that key must be revoked by whoever holds the
account it belongs to, or the history rewritten to remove it.

---

## Credits

- Pexels photography and footage: see `assets/PEXELS-CREDITS.md` and `assets/video/CREDITS.md`
  (the mosque-dome video's credit is in the former).
- The crest, the masjid campaign photo, the Jumu'ah photo and the Maktab chalkboard photo come
  from the trust's previous website.
- The "We are hiring" poster was AI-generated for this site.
