# Growia Shopify Privacy Policy

A standalone static privacy policy page for the Growia Shopify integration,
operated by AryaCode Technologies LLP.

---

## Deployment

### 1. Push to GitHub

```bash
git push -u origin main
```

### 2. Import into Vercel and deploy

1. Go to [vercel.com/new](https://vercel.com/new) and sign in.
2. Click **"Add New Project"** → **"Import Git Repository"**.
3. Connect your GitHub account, then select
   `bizmitratech/growia-shopify-privacy-policy`.
4. Framework Preset: **Other** (no build step needed).
5. Leave all build settings blank; Vercel will serve `index.html` directly.
6. Click **Deploy**.

Vercel will assign a URL like:
`https://growia-shopify-privacy-policy.vercel.app`

Use that URL when submitting to Shopify's Protected Customer Data review.

> **Custom domain:** Not configured yet. Using the Vercel-provided URL for now.
> To add a custom domain later, go to Vercel project → **Settings → Domains**.

---

## Maintenance

- **Any time you edit the policy content**, update the **"Last updated"** date
  near the top of `index.html` before committing (the `<span>` inside
  `<p class="meta">` in the `<header>`).

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Complete privacy policy page (self-contained, no dependencies) |
| `vercel.json` | Minimal Vercel static-site configuration |
| `.gitignore` | Standard ignores for Node, Vercel, and OS artefacts |
| `README.md` | This file |
