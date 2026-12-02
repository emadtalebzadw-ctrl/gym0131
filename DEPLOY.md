# Deploy the AXIS panel to Netlify

This repo's `public/` folder is a complete static site (index, AXIS-01 landing, The Observer). Pick whichever route fits you.

## A) Drag & drop (no token needed — 30 seconds)

1. Download `axis-panel-netlify.zip` (Actions → **Netlify deploy package** → latest run → Artifacts, or use the copy in this repo).
2. Open <https://app.netlify.com/drop>.
3. Drag the zip onto the page.
4. Netlify gives you a live URL immediately, e.g. `https://random-name-123.netlify.app`.

## B) Netlify CLI with a token (automated / repeatable)

1. Create a token: Netlify → User settings → Applications → **New access token**.
2. Run:
   ```bash
   export NETLIFY_AUTH_TOKEN=<your-token>
   npx netlify-cli deploy --prod --dir=public --site=<site-name-or-id>
   ```
   Omit `--site` to create a new site on first deploy.

> Never commit the token to this repo.

## C) Connect this GitHub repo to Netlify (auto-deploy on push)

In Netlify: **Add new site → Import an existing project → GitHub → this repo**, then set:

| Setting | Value |
|---|---|
| Build command | *(leave empty)* |
| Publish directory | `public` |

Every push to `master` redeploys automatically.

> Do **not** use the root `netlify.toml` from the relay project for this panel — it runs `npm run build`, which overwrites `public/` with a random relay template. If you import the repo and Netlify reads that config, either override the build command/publish dir in the UI or delete `netlify.toml` first.

## What gets deployed

```
public/
├── index.html            # AXIS INDUSTRIAL home
├── landing-page.html     # AXIS-01 Neural Link
├── the-observer.html     # The Observer
├── css/  js/             # styles & scripts
└── _headers  _redirects  # caching rules
```

All asset links are relative, so the panel works at the domain root or under a sub-path.
