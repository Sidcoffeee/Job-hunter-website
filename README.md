# JobHunter website

The landing page for **JobHunter**, a free Chrome extension for product-manager job seekers. The extension finds PM jobs every day, scores them against your profile, fills application forms and drafts recruiter emails. Everything stays on your machine, and you always press Submit yourself.

This repo holds only the website. The extension's code lives in its own repo.

## What's on the page

1. **Hero**: what JobHunter does, with a coded mock of the form assistant (green = from your profile, blue = written by local AI, yellow = left for you).
2. **The loop**: Find → Score → Fill → Track → Follow up.
3. **Six tools**: job discovery, match score, form assistant, recruiter email, company research, Applied tracker.
4. **How filling works**: the colour legend and the order in which answers are found.
5. **Where it works**: supported forms and job sites.
6. **Privacy**: no server, no analytics, no paid APIs, no cloud AI.
7. **Install**, **FAQ** and footer.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page |
| `styles.css` | All styles (off-white, one teal accent, cut corners from the logo) |
| `assets/` | Logo and favicon |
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
