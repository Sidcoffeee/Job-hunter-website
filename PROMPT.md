# Prompt: JobHunter landing page

Build a one-page marketing website for **JobHunter**, a free Chrome extension (Manifest V3) for product-manager job seekers in India. Plain HTML + CSS + a few lines of JS, no framework, no build step. Files live in this folder only (`jobhunter-website/`), never inside the extension repo.

## References (structure, not look)
- **opentowork.tools**: numbered sections (01, 02…), "the loop" framing, numbered tool cards, strong "nothing phones home / stops before Submit" trust copy, long honest FAQ.
- **Simplify Copilot (Chrome Web Store)**: one clear "Add to Chrome" CTA, outcome-first subheadline ("autofill job applications"), visible privacy stance.
- **100x.bot**: product-first hero that shows the tool working, not a stock illustration.

## Look (from the extension's own design tokens, `src/ui/styles.css`)
- Warm off-white paper `#f7f6f2`, ink `#1b2426`, one teal accent `#0b6b63` / logo tint `#5db3a7`. Light only (the extension is always light).
- Cards with the logo's cut corners (bevelled top-left / bottom-right).
- Headings in Bahnschrift / DIN-style sign font, body in Segoe UI / system-ui.
- Signature visual: the form assistant's outline colours. **Green** = from your profile, **blue** = written by local AI (review it), **yellow** = left for you. Use them in the hero mock and as a legend.

## Sections, in order
1. **Header**: logo, links (How it works, Features, Privacy, FAQ), "Install free" button.
2. **Hero**: eyebrow "Free Chrome extension · runs on your PC". Headline about finding PM jobs and filling forms while *you* press Submit. Sub: finds jobs every day, scores them, fills forms and drafts emails from your profile, nothing leaves your machine. CTAs: Install, See how it works. Visual: a coded mock of a Greenhouse-style form with green/blue/yellow fields next to the JobHunter side panel.
3. **01 The loop**: Find → Score → Fill → Track → Follow up.
4. **02 The tools** (6 cards): Job discovery, Match score, Form assistant, Recruiter email, Company research, Applied tracker & follow-ups. Each: one-line promise + 2–3 concrete facts from the README.
5. **03 Where it works**: forms it fills (Google Forms, Greenhouse, Lever, Ashby, Workable, any other form; LinkedIn Easy Apply as copy-ready answers; Workday not supported) and job sites it reads when you browse (Naukri, Instahyre, Wellfound, Hirist, IIMjobs, Indeed, Internshala, Cutshort, Foundit) and feeds it searches.
6. **04 Privacy**: no server, no telemetry, no paid APIs, no cloud LLM. Local AI = Gemini Nano in Chrome, Ollama, or rules only. Say honestly what other sites do see, and that data is stored unencrypted in the Chrome profile.
7. **05 Install**: today it is "Load unpacked" (4 steps). Leave a **marked placeholder** for the Chrome Web Store link.
8. **06 FAQ**: cost, does it submit for me, LinkedIn risk, which AI, where data lives, who it's for / can I change city and role, Workday.
9. **Footer**: logo, one-line summary, placeholder links (GitHub, Web Store, contact).

## Rules
- Never invent testimonials, user counts, ratings, logos or prices. Use only facts from the extension README; mark anything unknown as `[PLACEHOLDER: …]`.
- Plain, specific copy. No "revolutionize", "supercharge", "seamless".
- Accessible: semantic landmarks, skip link, visible focus rings, AA contrast, FAQ via `<details>`, works keyboard-only, respects `prefers-reduced-motion`.
- Responsive: phone (375), tablet (768), desktop (1280+).
