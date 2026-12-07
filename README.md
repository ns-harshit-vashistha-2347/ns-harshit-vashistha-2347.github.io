# Harshit Vashistha — Portfolio (v8)

A single-page static site: plain HTML, CSS and a little JavaScript. There's no build step and nothing to install.

## Files

- `index.html` is the whole site.
- `resume.pdf` is the file the "Download resume" buttons link to. It already includes the Claude Certified Developer – Foundations certification. Replace it whenever you update your resume, and keep the same name.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## What's new in v8

- New dark design built around machine learning. The hero shows your work as a neural network: skills on the left feed your featured projects on the right. Hover or tap a node to light up its path; clicking a project jumps to it. Edit the skills, projects and their links in the `NET` object near the bottom of `index.html`.
- Dark charcoal background with a blue scale (deep to light blue) for network activations, metric bars and the small project visuals.
- Your name now scales to the width of its column, so it can't overlap the network on any screen size.
- Both certifications have verify buttons: Credly for Claude Certified Developer – Foundations, Microsoft Learn for the Azure AI Engineer Associate. Both lines in `resume.pdf` are clickable too.
- A separate Education section covers the B.Tech and Class XII (CBSE).
- Copy says the projects shown are a selection from your client work.

## Adding Higgsfield images or clips

1. Make a folder called `assets` next to `index.html` and put your files in it. Keep images under about 300 KB and clips under about 2–3 MB, as muted MP4 or WebM.
2. **Project visuals:** find the project in `index.html` and set the `data-src` attribute on its `<figure class="viz">`, for example `data-src="assets/steadywell.jpg"` or `data-src="assets/steadywell.mp4"`. The image or clip replaces the drawn visual. Clips loop silently.

Leave the attribute empty to keep the drawn visual. Visitors whose system is set to reduce motion see clips paused on their first frame.

## Deploy free on GitHub Pages

1. Open your existing site repository on GitHub (for example `vashisthaharshit.github.io`).
2. Click **Add file → Upload files**, drag in `index.html`, `resume.pdf`, `.nojekyll` (and the `assets` folder if you made one), then **Commit**. This replaces the old files.
3. Wait 1–2 minutes and refresh your site.

If you prefer the command line, from a clone of the repository:

```bash
git add .
git commit -m "Portfolio v8: neural network redesign"
git push
```

## Other free hosts

- **Netlify Drop:** go to https://app.netlify.com/drop and drag this folder onto the page.
- **Vercel / Cloudflare Pages:** import the GitHub repo; no build command and output directory `/`.

## Colours and fonts

The colours are variables at the top of the `<style>` block: `--bg` for the background, and `--v0` to `--v4` for the blue scale (deep to light). Fonts are Unbounded (name and headings), IBM Plex Sans (text) and IBM Plex Mono (labels and numbers), loaded from Google Fonts.
