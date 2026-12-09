# WAFA Umrah Taxi — FULL AGENT HANDOVER README

This repository contains the **complete Umrah taxi website folder** as a standalone project. It is separate from the main Wafa Smart Tech site.

## 0. FAST START

| Item | Value |
|---|---|
| Repo | https://github.com/sastishoppingstore/wafasmart-umrah-taxi |
| Branch | `main` |
| GitHub secrets present | `FIREBASE_TOKEN`, `FIREBASE_PROJECT` (= `wafasmart-tech`) |
| Main site repo (different project) | https://github.com/sastishoppingstore/wafasmart-tech-full |
| Firebase login account | `sastishopping.store@gmail.com` |
| Site contact email (main site) | `devcommunitypk@gmail.com` |

Nothing is git-ignored in this repo. Clone it and every file is present.

## 1. WHAT IS INSIDE

```
umrah-taxi-site/
├── README.md                ← this file
├── demo101/index.html       ← WAFA MRA TAXI | Premium Umrah Transportation
├── demo102/index.html       ← WAFA Umrah Taxi | وفاء تاكسي العمرة
└── demo103/index.html       ← WAFA Umrah Taxi | وافا تاكسي العمرة
```

Each folder is a **complete, independent static page** with its own design, colors, layout and animations. They are three separate design variants of the same Umrah taxi concept — do not merge them into one design.

Images, fonts and icons are loaded from remote URLs inside each HTML file (Unsplash, Google Fonts, etc.). There are no local asset folders to copy.

## 2. HOW TO PREVIEW / DEPLOY

Preview locally:
```bash
cd demo101
python3 -m http.server 8000
# open http://localhost:8000
```

Deploy to Firebase Hosting from a machine that has the token:
```bash
npm install -g firebase-tools
firebase deploy --only hosting --project wafasmart-tech --token "$FIREBASE_TOKEN"
```

The main site repo has a GitHub Actions workflow that deploys on push using the same secrets. If you want this repo to auto-deploy too, add an equivalent `.github/workflows/firebase-deploy.yml` and a `firebase.json` / `.firebaserc` pointing `public` at the folder you want to serve.

## 3. RULES FOR A NEW AGENT

1. Edit the relevant `demo*/index.html` directly — there is no build script or generator here.
2. Keep the three demos visually separate. Do not copy one design into another.
3. Do not replace remote image URLs unless explicitly asked.
4. Phone/contact details inside these pages are demo content; confirm with the client before treating them as official.
5. Do not paste tokens into files or chat. Use GitHub Secrets / environment variables.

A copy of these pages also exists under `dist/demo101`–`dist/demo103` in the main `wafasmart-tech-full` repository, where they are part of the deployed site's demo collection.
