# Privaipv

Static privacy policy site for [PrivAI](../PrivAI). Deploy this folder to Netlify for your Google Play Store listing URL.

## Deploy to Netlify

### Option A — Netlify CLI

```bash
cd Privaipv
npx netlify deploy --prod --dir=.
```

### Option B — Netlify Dashboard

1. Sign in at [netlify.com](https://www.netlify.com/).
2. **Add new site** → **Import an existing project** (or drag-and-drop this folder).
3. Set **Publish directory** to `.` (the Privaipv root).
4. Deploy.

No build command is required — the site is plain HTML and CSS.

## Before going live

1. Update the contact email in `index.html` (`privacy@privai.app` placeholder).
2. Point your Play Store privacy policy URL to the deployed Netlify site (e.g. `https://your-site.netlify.app`).
