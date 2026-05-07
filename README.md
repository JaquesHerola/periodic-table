# Periodic Table — Interactive PWA

An interactive periodic table of all 118 elements. Works as a web app and installs on iPhone, Mac, and PC.

## Files

- `index.html` — the full app
- `manifest.json` — makes it installable as a PWA
- `sw.js` — service worker (offline support)
- `icon-192.svg` / `icon-512.svg` — app icons

---

## Deploy to GitHub Pages (step by step)

### Step 1 — Create a new repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** button in the top-right corner → **New repository**
3. Name it: `periodic-table`
4. Leave it set to **Public**
5. Do NOT tick "Add a README file" (we already have one)
6. Click **Create repository**

### Step 2 — Upload the files

1. On the empty repository page, click **uploading an existing file**
2. Drag all 6 files into the upload area:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.svg`
   - `icon-512.svg`
   - `README.md`
3. Scroll down and click **Commit changes**

### Step 3 — Enable GitHub Pages

1. Click the **Settings** tab (top of your repository)
2. In the left sidebar, click **Pages**
3. Under "Source", select **Deploy from a branch**
4. Set Branch to **main** and folder to **/ (root)**
5. Click **Save**

After about 60 seconds your app is live at:
```
https://YOUR-USERNAME.github.io/periodic-table/
```

---

## Install on iPhone

1. Open the URL above in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow pointing up)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add**

The app now appears on your home screen with its icon, opens full-screen with no browser bar.

## Install on Mac

1. Open the URL in **Safari**
2. In the menu bar: **File → Add to Dock**

Or in Chrome/Edge:
1. Look for the install icon (⊕) in the address bar
2. Click **Install**

## Install on Windows

1. Open the URL in **Chrome** or **Edge**
2. Look for the install icon (⊕) in the address bar, or go to the browser menu → **Install Periodic Table**
3. Click **Install**

---

## Offline support

Once visited once, the app works fully offline — the service worker caches all files locally.
