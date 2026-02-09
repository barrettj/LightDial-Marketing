# LightDial Marketing & Waitlist Documentation

This document explains how the landing page, waitlist system, and data export work.

## 🚀 Waitlist Infrastructure

The waitlist uses your existing Cloudflare Worker to handle submissions and store them securely in KV.

### Submission Flow
1. **Frontend:** `marketing/index.html` captures the user's email.
2. **API:** Sends a `POST` request to `https://lightdial-auth.abbertantobjects.workers.dev/waitlist`.
3. **Database:** The Worker saves the email to the `OAUTH_STATE` KV namespace with the prefix `waitlist:`.

---

## 📊 How to Access Waitlist Data

There are three ways to see who has signed up:

### 1. The Admin Endpoint (JSON Export)
You can fetch the entire list as JSON by visiting this URL in your browser:
`https://lightdial-auth.abbertantobjects.workers.dev/admin/waitlist?token=YOUR_ADMIN_TOKEN`

**⚠️ Action Required:** You must set your `ADMIN_TOKEN` secret in Cloudflare for this to work:
```bash
wrangler secret put ADMIN_TOKEN
```
*(Enter a long, secure string of your choice.)*

### 2. Cloudflare Dashboard (GUI)
1. Log in to [dash.cloudflare.com](https://dash.cloudflare.com).
2. Go to **Workers & Pages** > **KV**.
3. Select the `OAUTH_STATE` namespace.
4. Filter keys by the prefix `waitlist:`.

### 3. Wrangler CLI (Terminal)
List all keys directly from your terminal:
```bash
wrangler kv:key list --binding OAUTH_STATE --prefix "waitlist:"
```

---

## 🎨 Landing Page Customization

The landing page is located at `marketing/index.html`. 

### Key Sections
- **Hero:** Contains the "Coming Soon" messaging and waitlist form.
- **Gallery:** Interactive tabbed section showcasing different LCD layouts.
- **Compatibility:** List of supported smart home brands with consistent SVG icons.

### Updating Content
- To change the **Waitlist API URL**, search for `const WORKER_URL` in the `<script>` section.
- To add **Actual Screenshots**, replace the `[ SCREENSHOT: ... ]` placeholders in the `.gallery-content` section with `<img>` tags.

---

## 🏗 Deployment (GitHub Pages)

To host the landing page for free on GitHub Pages:
1. Create a **new public repository** on GitHub (e.g., `LightDial-Marketing`).
2. Run the following inside the `marketing/` folder:
```bash
git init
git add .
git commit -m "Initial marketing site"
git remote add origin https://github.com/abbertantobjects/LightDial-Marketing.git
git push -u origin main
```
3. Enable **GitHub Pages** in the repository settings.
