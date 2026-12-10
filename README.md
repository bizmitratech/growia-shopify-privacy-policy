# Growia Shopify Privacy Policy

A standalone static privacy policy page for the Growia Shopify integration,
operated by AryaCode Technologies LLP.

---

## Deployment

### 1. Push to GitHub

```bash
# From inside this folder (already initialised with git init and remote set):
git push -u origin main
```

> Make sure you are authenticated in this terminal session as a collaborator
> on the **bizmitratech** GitHub account/organisation before running the push.
> If using VS Code's built-in git credential manager, sign in via
> **Source Control → … → Remotes** or run `git credential approve` if needed.

### 2. Import into Vercel and deploy

1. Go to [vercel.com/new](https://vercel.com/new) and sign in.
2. Click **"Add New Project"** → **"Import Git Repository"**.
3. Connect your GitHub account if not already connected, then select
   `bizmitratech/growia-shopify-privacy-policy`.
4. Framework Preset: **Other** (no build step needed — it's a static HTML file).
5. Leave all build settings blank; Vercel will serve `index.html` directly.
6. Click **Deploy**.

### 3. Custom domain

- The privacy policy page will be live at:
  **`growia.ai/privacy-policy`** (once domain routing is configured in Vercel)
- `growia.in` redirects to `growia.ai` as the main domain; the privacy policy
  will therefore also be reachable at `growia.in/privacy-policy` via that redirect.
- In the Vercel project settings → **Domains**, add `growia.ai` and configure
  a path rewrite or use this repo's deployment as the target for that path.

---

## Maintenance

- **Any time you edit the policy content**, update the **"Last updated"** date
  near the top of `index.html` before committing.
- The date is in the `<span>` inside the `<p class="meta">` element in the
  `<header>` section.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete privacy policy page (self-contained, no dependencies) |
| `vercel.json` | Minimal Vercel static-site configuration |
| `.gitignore` | Standard ignores for Node, Vercel, and OS artefacts |
| `README.md` | This file |
