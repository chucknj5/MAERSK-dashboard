# Maersk Dashboard — Netlify Deploy

This folder is a complete, ready-to-deploy package for the Maersk Staffing Dashboard.

## What's in here
- `index.html` — the dashboard itself (calls the Netlify Function below instead of SmartSuite directly, so it works around browser CORS blocks)
- `netlify.toml` — tells Netlify where to find the serverless function
- `netlify/functions/smartsuite-proxy.mjs` — a small server-side proxy that forwards requests to SmartSuite's API (server-to-server calls aren't subject to CORS)

## Deploy via GitHub + Netlify

1. **Create a GitHub repo** (e.g. `maersk-dashboard`)

2. **Upload these files, preserving the folder structure**
   - Command line (preserves folders automatically):
     ```bash
     cd maersk_netlify_deploy
     git init
     git add .
     git commit -m "Maersk dashboard"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/maersk-dashboard.git
     git push -u origin main
     ```
   - Or GitHub's web uploader — just make sure `netlify/functions/smartsuite-proxy.mjs` ends up at exactly that path. Safest way: on the repo page, click **Add file → Create new file**, type `netlify/functions/smartsuite-proxy.mjs` as the filename (the slashes make GitHub create the folders), then paste the file's contents in and commit. Upload `index.html` and `netlify.toml` separately via drag-and-drop.

3. **Connect Netlify to the repo**
   - app.netlify.com → **Add new site → Import an existing project → GitHub**
   - If the repo doesn't show up in the list: go to github.com/settings/installations → find **Netlify** → **Configure** → make sure the repo is checked under "repository access," then go back and refresh Netlify's import screen
   - Select the repo, leave build settings as default, **Deploy site**

4. **Test it**
   - Open the live URL, click **Sync** — it should pull SmartSuite data through the proxy function without hitting the CORS error you saw before.

## Notes
- **Setup:** in Netlify > Project configuration > Environment variables, set `SMARTSUITE_TOKEN` (the SmartSuite key) and `SITE_PASSWORD` (the login password), then redeploy. Never put the key in these files.
- The site asks for a password before any page loads (`netlify/edge-functions/site-password.js`). Any username works.
- Only the SmartSuite tables listed in `smartsuite-proxy.mjs` can be read. Add a table ID there if a dashboard needs a new one.
- This `index.html` is the Netlify version, wired to the proxy — it won't work as a plain double-clicked local file (there's no Netlify Function to call outside of a real Netlify deployment). Use your existing `maersk_staffing.html` for local/offline use instead.
