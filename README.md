# M.Sc.(IT) Study Planner — Offline PWA with GitHub Sync

A minimal dark phone-first study planner for LPU M.Sc.(IT) (Terms 1–4) with a uniform whole-day schedule (Day 1 – Day 182), one-tap **Copy Details** study prompt, and **Mark as Done** synced directly to `progress.json` in your GitHub repo.

## 1. Host on GitHub Pages
1. Create a new GitHub repository (e.g. `mscit-study-planner`).
2. Unzip this file and upload all contents (`index.html`, `manifest.webmanifest`, `sw.js`, `progress.json`, `icons/`) to the root of the repository.
3. Go to **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**.
4. Open your live URL on your phone and tap **Add to Home screen / Install app**.

## 2. Enable GitHub Progress Sync (Optional)
1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Select only your `mscit-study-planner` repo and grant **Contents: Read and write**.
3. Tap the **GitHub icon** (or **Sync**) in the app header, enter your Username, Repo, Branch (`main`), and Token, then tap **Save & Sync**. Every **Mark as Done** tap will now save straight to `progress.json` in your repo.
