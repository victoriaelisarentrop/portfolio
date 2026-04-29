# Victoria Rentrop — Technical Portfolio

Static portfolio site. No build step. Two files do the work:

- `index.html` — content
- `style.css` — design

Open `index.html` in a browser to preview locally.

## Hosting (free, public HTTPS, recommended path)

The simplest path is **GitHub Pages**. End URL pattern:
`https://<your-github-username>.github.io/portfolio/` (or a custom domain later).

### One-time setup (10 minutes)

1. Create a free GitHub account at https://github.com/signup if you don't have one.
2. Install GitHub Desktop from https://desktop.github.com (the GUI is easier than the command line for first-time setup).
3. In GitHub Desktop: **File → Add local repository** → pick `/Users/victoriarentrop/GStack/portfolio`. Click "Create a repository" when it prompts you to.
4. Name the repo `portfolio` (or anything you like). Click **Publish repository** in the top toolbar. Uncheck "Keep this code private" so GitHub Pages can serve it.
5. Open the repo on github.com → **Settings → Pages**.
6. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**. Save.
7. Wait ~1 minute. The page URL appears at the top of that same Settings → Pages screen.

That URL is your shareable HTTPS link. Every time you push a new commit, GitHub Pages re-deploys automatically.

### Optional: custom domain

If you'd like `victoriarentrop.com` instead, buy the domain (Namecheap, Cloudflare Registrar, etc.), then in GitHub Pages → "Custom domain" enter the domain and add the DNS records GitHub shows you. HTTPS is automatic.

## Editing

The site is a single page. To change anything:

- Text changes: open `index.html`, edit the words. Save. Refresh the browser.
- Color or font changes: open `style.css` and edit the variables at the top under `:root`.

If you want to add a third project later, copy one of the existing `<section id="…">` blocks in `index.html` and adjust.
