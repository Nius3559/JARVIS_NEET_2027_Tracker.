# NEET UG 2027 Chapter Tracker

## Files
- `index.html` — tracker interface and JavaScript
- `style.css` — responsive styling
- `manifest.webmanifest` — installable app metadata
- `service-worker.js` — offline caching (requires HTTPS or localhost)
- `icon.svg` — app icon

## Use on a phone
1. Extract the ZIP.
2. Keep all files together in one folder.
3. Upload the folder contents to a static website host (not the ZIP itself).
4. Open the resulting HTTPS website in Chrome.
5. Use Chrome's menu > Add to Home screen / Install app, if offered.

## Publish online with GitHub Pages
1. Sign in to GitHub and create a new public repository.
2. Upload all files in this folder to the repository's root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish; it will show your public website URL.

## Progress storage
Chapter progress is saved in the browser's local storage on that device/browser.
It does not automatically sync between different devices or browsers.
