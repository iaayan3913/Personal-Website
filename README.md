# Personal Portfolio Engineering Platform

A multi-page portfolio engineered to showcase academic developments, research milestones, and hardware robotics pipelines. Built entirely with pure, modular vanilla architecture—completely free of bulky external frameworks—maximizing rendering speeds and lightweight portable maintainability.

**🌐 Live Production Link:** [https://aayan-islam.vercel.app](https://aayan-islam.vercel.app)  
**Mirror (GitHub Pages):** [https://iaayan3913.github.io/Personal-Website/](https://iaayan3913.github.io/Personal-Website/)

---

## Repository Structure 
```directory
├── index.html              # Home page
├── experiencesplit.html    # Timeline of all experiences
├── educationsplit.html     # Academics and internships
├── projectssplit.html      # All university and personal projects
├── 404.html                # Shown by Vercel / GitHub Pages for any missing URL
├── vercel.json             # Vercel config: cache + security headers
├── .vercelignore           # Repo files that are not uploaded to Vercel
├── .nojekyll               # Tells GitHub Pages to serve the files as-is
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

**Vercel (primary).** The GitHub repo is connected to a Vercel project (Framework preset: *Other*, no build command, output directory = repo root). Every push to `main` goes live on the production URL; every push to any other branch gets its own preview URL, so check changes there before merging. `vercel.json` adds caching for `Images/` and `Logos/` and a few security headers.

**GitHub Pages (mirror).** `.github/workflows/static.yml` still publishes `main` to GitHub Pages. Disable it under *Settings → Pages* once Vercel is the only host.

**Changing the domain.** The share-preview and canonical tags in the four page files use absolute URLs. If the site moves to a new domain, update them all at once:

```bash
sed -i 's#https://aayan-islam.vercel.app/#https://NEW-DOMAIN/#g' index.html experiencesplit.html educationsplit.html projectssplit.html
```

All asset paths are relative and case-sensitive on both hosts (`Images/PaperCut1.png` is not `Images/papercut1.png`), so match file names exactly when adding media.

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

