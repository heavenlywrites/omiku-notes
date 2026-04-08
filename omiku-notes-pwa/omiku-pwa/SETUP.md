# omiku notes — PWA Setup Guide

## What you need (all free)
- GitHub account → github.com
- Vercel account → vercel.com (sign up with GitHub)

---

## Step 1 — Upload to GitHub

1. Go to **github.com** and sign up / sign in
2. Click the **+** button → **New repository**
3. Name it `omiku-notes`, make it **Public**, click **Create repository**
4. Click **uploading an existing file**
5. Upload ALL the files keeping the folder structure:
   ```
   index.html
   package.json
   vite.config.js
   src/
     main.jsx
     App.jsx
   public/
     manifest.json
     sw.js
     icon-192.png
     icon-512.png
   ```
6. Click **Commit changes**

---

## Step 2 — Deploy on Vercel

1. Go to **vercel.com** → Sign up with GitHub
2. Click **Add New Project**
3. Find your `omiku-notes` repo and click **Import**
4. Leave all settings as default — Vercel auto-detects Vite
5. Click **Deploy**
6. Wait ~1 minute — you'll get a URL like `omiku-notes.vercel.app` 🎉

---

## Step 3 — Install on iPhone

1. Open the Vercel URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow at bottom)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add**

The app is now on your home screen with the pink icon — no App Store needed!

---

## Updating the app later

Whenever you change App.jsx and push to GitHub, Vercel automatically redeploys. The app on your phone updates the next time you open it.
