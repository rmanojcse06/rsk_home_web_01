# RSK Enterprises Website

Minimal, futuristic single-page website for RSK Enterprises targeting healthcare BDEs in US & Canada.

## 🚀 Deploy to GitHub Pages (Free)

1. Create a new public GitHub repository (e.g. `rsk-enterprises`)
2. Push files:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/rsk-enterprises.git
   git branch -M main
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source: Deploy from branch → Branch: main → / (root)**
4. Your site will be live at `https://YOUR_USERNAME.github.io/rsk-enterprises` within 2 minutes

## ⚡ Add Cloudflare CDN (Free, Recommended)

1. Sign up at https://cloudflare.com (free plan)
2. Add your domain (or use a free `.pages.dev` subdomain with Cloudflare Pages instead of GitHub Pages)
3. If using a custom domain: point your domain's DNS nameservers to Cloudflare, then set a CNAME record pointing to `YOUR_USERNAME.github.io`
4. Cloudflare handles HTTPS + global CDN automatically

## 📧 Contact Form (Web3Forms — set up)

The form sends every enquiry by email through Web3Forms (free: 250 submissions/month).
The access key is already in all four `index*.html` files. Enquiries go to the email address the key was created with.
To change the recipient, create a new key at https://web3forms.com with the new address and replace the
`access_key` value in each file.

## 💬 Set Up Live Chat (Tawk.to — Free Forever)

1. Sign up at https://www.tawk.to (completely free, no branding)
2. Create a property named "RSK Global Services"
3. Go to **Administration → Chat Widget → Embed Code**
4. In `index.html`, find the `<!-- REPLACE: Paste Tawk.to script here -->` comment near the bottom
5. Paste the script tag provided by Tawk.to above or below that comment
6. Download the Tawk.to mobile app to get live notifications when BDEs chat

## ✏️ Update Contact Email

The site shows `info@rskglobalservices.com` (forwarded to Gmail by Cloudflare Email Routing). To change it, find and replace it in all 4 `index*.html` files — 4 places each (contact section, footer, two error messages).

## 📁 File Structure

```
rsk-enterprises/
├── index.html   ← entire website (HTML + CSS + JS all inline)
└── README.md    ← this file
```
