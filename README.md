# Personal Portfolio Engineering Platform

A multi-page portfolio engineered to showcase academic developments, research milestones, and hardware robotics pipelines. Built entirely with pure, modular vanilla architecture—completely free of bulky external frameworks—maximizing rendering speeds and lightweight portable maintainability.

**🌐 Live Production Link:** [https://aayan-islam.vercel.app](https://aayan-islam.vercel.app)

---

## Repository Structure 
```directory
├── index.html              # Home page            → /
├── experience.html         # Experience timeline   → /experience
├── education.html          # Academics, internships → /education
├── projects.html           # All projects          → /projects
├── 404.html                # Shown by Vercel for any missing URL
├── vercel.json             # Vercel config: clean URLs, old-URL redirects, headers
├── .vercelignore           # Repo files that are not uploaded to Vercel
├── stylesplit.css          # CSS file 
├── appsplit.js             # Automated dynamic runtime calculations & execution script
├── Images/                 # Media repository holding profile photos and clip loops
│   └── thumbs/             # Web-sized copies + video posters (run tools/make_thumbs.py after adding media)
├── tools/make_thumbs.py    # Regenerates Images/thumbs/
├── tools/compress_videos.py # Re-encodes Images/*.mp4 for the web (run after adding a video)
├── Logos/                  # All company logos used 
└── Reports/                # Technical write-ups and PDF academic research reports
```


## 🚀 Deployment

The site is plain static files, so there is no build step.

The GitHub repo is connected to a Vercel project (Framework preset: *Other*, no build command, output directory = repo root). Every push to `main` goes live on the production URL; every push to any other branch gets its own preview URL, so check changes there before merging. `vercel.json` turns on clean URLs (`projects.html` is served at `/projects`, and `/projects.html` redirects there), permanently redirects the old `*split.html` addresses, and adds caching for `Images/` and `Logos/` plus a few security headers.

**Local preview.** Internal links use root paths like `/projects`, so open the site through a local server that understands clean URLs rather than double-clicking the files:

```bash
npx serve .
```

**Analytics.** Every page loads Vercel Web Analytics (`/_vercel/insights/script.js`, cookieless). View visitors under *Project → Analytics* in the Vercel dashboard.

**Changing the domain.** The share-preview and canonical tags in the four page files use absolute URLs. If the site moves to a new domain, update them all at once:

```bash
sed -i 's#https://aayan-islam.vercel.app/#https://NEW-DOMAIN/#g' index.html experience.html education.html projects.html
```

All asset paths are relative and case-sensitive on Vercel (`Images/PaperCut1.png` is not `Images/papercut1.png`), so match file names exactly when adding media.

## ✨ Interactions

All of these live in `appsplit.js` and switch themselves off for visitors who prefer reduced motion:

- **Search palette** — `Ctrl/⌘ + K` or `/` searches every page, project, role and link. Projects and roles are read from `DATA`, so new entries appear automatically.
- **Cursor light** — the grid, the hero name and each card light up around the cursor; cards tilt towards it.
- **Video previews** — a card whose project has an `.mp4` plays it on hover.
- **Hero slideshow** — progress bar, pauses on hover, click to skip.
- **Count-up stats, achievements marquee, scroll-filled experience timeline, page cross-fades.**
- **Footer contact block** — rendered on every page from the `CONTACT` object at the top of the rendering section.

## 🎨 Aesthetic System Architecture

The platform's visual identity relies heavily on **CSS Custom Properties (Variables)** to enforce strict, modular color tokens site-wide. Shifting color palettes or deploying custom color schemas can be executed instantaneously by altering the root token mapping blocks inside `stylesplit.css`:

```css
:root {
  --bg-color: #0D0F0E;         /* Near-black charcoal foundation */
  --surface-color: #111A14;    /* Dark moss green surfaces & card backings */
  --primary-accent: #C6F135;   /* Electric chartreuse highlighting indicators */
  --secondary-accent: #E8A030; /* Warm amber operational secondary */
  --muted-text: #8BAF8E;       /* Pale sage metadata markers */
  --body-text: #E8EDE9;        /* Off-white highly legible body copy */
}
```

