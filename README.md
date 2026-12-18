# VapeRanger Ads — 2027 Media Guide

Static advertising portal for **https://ads.vaperanger.com**.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site in one self-contained file. CSS, JavaScript and all images (base64 data URIs) are inlined, so it needs no other assets. |
| `source/VapeRanger-2027.js` | A readable copy of the campaign-calculator script that is inlined at the bottom of `index.html`. Reference only: the page does not load it. If you change it, paste the change into the `<script>` block in `index.html` too. |
| `404.html` | Not-found page. It also forwards old Shopify payment links (`/<shop-id>/invoices/<token>`, `/checkouts/`, `/orders/`) to the same path on the Shopify store set in `SHOPIFY_HOST`, so links sent before the move keep working. |
| `CNAME` | Custom domain for GitHub Pages (`ads.vaperanger.com`). Other hosts ignore it. |

The site was generated with ChatGPT. The "Build your campaign" calculator opens a pre-filled email inquiry (`mailto:`) and has no backend.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```powershell
python -m http.server 8000
```

Then visit http://localhost:8000.

## Hosting at ads.vaperanger.com

Any static host works. With **GitHub Pages**:

1. Push this repo to GitHub.
2. Go to **Settings → Pages** and deploy from the `main` branch, `/ (root)` folder.
3. At the DNS provider for vaperanger.com, add a `CNAME` record: `ads` → `<github-username-or-org>.github.io`.
4. Once DNS resolves, turn on **Enforce HTTPS** in the Pages settings.

Netlify, Cloudflare Pages or S3 work the same way: publish the repo root, then point an `ads` CNAME record at the host.
