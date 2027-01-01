# JobHunter website

The landing page for **JobHunter**, a free Chrome extension for product-manager job seekers. The extension finds PM jobs every day, scores them against your profile, fills application forms and drafts recruiter emails. Everything stays on your machine, and you always press Submit yourself.

This repo holds only the website. The extension's code lives in its own repo.

## What's on the page

1. **Hero**: what JobHunter does, with a coded mock of the form assistant (green = from your profile, blue = written by local AI, yellow = left for you).
2. **How it works**: Find, Score, Fill, Track, Follow up.
3. **Features**: job search, match score, form filling, recruiter email, company research, application tracker.
4. **How forms are filled**: the colour legend and where answers come from.
5. **Supported sites**: forms it fills and job sites it reads, with their logos.
6. **Privacy**: what stays on your computer, the local AI options, what sites see, permissions.
7. **Install**, **FAQ**, closing call to action and footer.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page |
| `styles.css` | All styles (off-white, one teal accent, cut corners from the logo) |
| `assets/` | Logo, favicon, and `logos/` with the site icons shown under Supported sites |
| `PROMPT.md` | The brief the page was built from |

Plain HTML and CSS, no framework and no build step.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 5178
```

then go to http://localhost:5178.

## Publish

GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / root*. The site updates on every push to `main`.

## Still to fill in

Search the page for `[PLACEHOLDER` to find:

- Chrome Web Store link (and the "Add to Chrome" button)
- Link to the extension's source code
- Contact link in the footer
