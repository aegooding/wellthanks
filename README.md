# Well Thanks Foundation — website rebuild

A fresh, self-hosted rebuild of wellthanks.org.au. Plain HTML/CSS/JS —
no framework, no build step, no Squarespace subscription.

## What's here

- `index.html`, `impact.html`, `team.html`, `get-involved.html`,
  `our-story.html`, `donate.html` — the six pages from the original site
- `css/style.css` — the whole design system (colours, type, components)
- `js/main.js` — mobile nav toggle only
- `images/` — placeholder photography (soft gradient blocks) standing in
  for your real photos, sized to the exact slot they'll fill

## Deploying to Vercel (free)

1. Create a new GitHub repo and push this folder to it, **or**
2. Install the Vercel CLI (`npm i -g vercel`), `cd` into this folder, and
   run `vercel` — it'll detect it as a static site automatically.
3. Point your `wellthanks.org.au` DNS at Vercel once the project is live
   (Vercel's dashboard walks you through the CNAME/A record).

No environment variables or build settings needed — it's static.

## Things to finish before it replaces the live site

1. **Real photography.** Every image in `images/` is a placeholder.
   Swap in your existing Squarespace photos (download the originals from
   your Squarespace media library) or new shots — same filenames, same
   folder, and they'll drop straight into place at the right size.
2. **Our Story page copy.** Squarespace was rate-limiting my requests
   for this one page while I built the site, so `our-story.html` has a
   placeholder paragraph clearly marked — drop your real copy in.
3. **Donate page processing.** The old `/donate` page used Squarespace's
   built-in commerce. You'll need to connect a real payment processor —
   common options for an AU charity are Stripe (a simple custom form),
   GiveNow, or just linking out to your existing STRYDE4/Grassrootz
   fundraising page. The button layout is ready in `donate.html`, it
   just needs wiring up.
4. **Supporter logos.** `images/supporter-1.png` through `-5.png` are
   placeholders — swap in the real corporate/foundation logos.

## Design notes

Palette and type are chosen to feel warm and human rather than
corporate: sage green + dusty coral + a warm parchment background,
paired with Fraunces (display) and Karla (body). The thin contour
lines in page headers and the wavy divider between sections are a
nod to the regional Tasmanian and Victorian communities the
Foundation actually funds programs in.
