# Luneth legal pages

This folder contains a small static website for GitHub Pages:

- `index.html` — landing page
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy
- `style.css` — shared styling

## Before publishing

1. Replace `[ADD A CONTACT EMAIL OR DISCORD SUPPORT LINK BEFORE PUBLISHING]` in both legal pages with a contact method you control.
2. Verify the Privacy Policy against the actual deployed bot code and hosting configuration. In particular, confirm which user-related records are stored, in which files/database, who can access them, and how long they are retained.
3. Edit the descriptions if any listed feature is not enabled or if your bot processes additional information.

## Publish with GitHub Pages

1. On GitHub, create a **public** repository named `luneth-legal` (or another name you prefer).
2. Upload all five files from this folder to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to finish publishing. The site URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/luneth-legal/`

Your Discord URLs will then be:
- Terms of Service: `https://YOUR-GITHUB-USERNAME.github.io/luneth-legal/terms.html`
- Privacy Policy: `https://YOUR-GITHUB-USERNAME.github.io/luneth-legal/privacy.html`

Use your real GitHub username and repository name; do not paste the example URLs unchanged.

## Discord Developer Portal

In your application's General Information page:
- **Terms of Service URL** → the published `terms.html` URL
- **Privacy Policy URL** → the published `privacy.html` URL
- **Interactions Endpoint URL** → leave blank while the bot uses a Discord Gateway connection (discord.py).
- **Linked Roles Verification URL** → leave blank unless you implement Discord Linked Roles verification.

These pages are informational templates, not legal advice.
