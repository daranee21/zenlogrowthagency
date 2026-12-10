# Zenlo Growth website

Plain static site. No build step.

- `index.html` the whole page
- `assets/` logo, case-study photos, reels and posters
- `netlify.toml` Netlify settings (publish the root folder)

## Go live (GitHub + Netlify)
1. Create a GitHub repo, upload everything in this folder.
2. Netlify > Add new site > Import from GitHub > pick the repo.
   Build command: leave empty. Publish directory: `.`
3. Every push to the repo updates the live site.

## Before launch
- Lead form: send one test lead, then click the FormSubmit activation link in contact.zenlogrowth@gmail.com once.
- Footer still shows `[LinkedIn]` and `[YouTube]` placeholders.
- After you have your domain, set the full image address in `index.html`:
  `<meta property="og:image" content="https://YOURDOMAIN/assets/og.png">`
