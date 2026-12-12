# Nathan's Counter

A minimalist, distraction-free counter web app (`nathan-counter`) supporting exact integer precision from `-1,000,000,000,000` to `1,000,000,000,000` (1 Trillion), packaged for GitHub Pages.

## Features

- Post-intro mode selection with **Negotiate** (bargain for a 15–25 scoop goal with randomized offer acceptance weighted by closeness to the initial offer, rejecting any offer under 10) and **Counter** (jump straight into counting)
- Exact integer counting up to 1 Trillion (with optional negative values) in **Base 10 (DEC)**, **Base 2 (BIN)**, and **Base 16 (HEX)**
- Live cross-base conversions (DEC / BIN / HEX) and bit-length readouts
- Multiple saved counters with independent bases, themes, step sizes, and goals (`localStorage`)
- Inline click-to-edit values supporting decimal shorthand (`10k`, `2.5m`, `500b`, `1t`) as well as binary (`0b...`), hex (`0x...`), and explicit decimal (`0d...`) input
- Base-aware quick step multiplier pills (powers of 10, powers of 2, or powers of 16) and press-and-hold acceleration
- Keyboard shortcuts (`Space`/`↑`/`→`/`+`, `↓`/`←`/`-`, `B` to cycle base, `R`, `S`, `M`) and subtle Web Audio sound effects
- 8 built-in color themes and responsive mobile/desktop layouts
- Installable Progressive Web App (PWA): on Android Chrome use **⋮ → Install app / Add to Home screen** to run it full-screen like a native app, with offline support via a service worker

## Installing as an App (Android)

1. Open the GitHub Pages site in Chrome on Android.
2. Tap the **Install** prompt, or open the **⋮** menu and choose **Install app** (or **Add to Home screen**).
3. Launch "Counter" from your home screen / app drawer — it opens in its own standalone window and works offline.

PWA files: `manifest.webmanifest`, `sw.js`, and `icons/`. When you change `index.html` or other app files, bump `CACHE_VERSION` in `sw.js` so installed apps pick up the update promptly.

## Local Usage

Open `index.html` directly in any modern browser, or serve the directory with any static HTTP server.

## Deploying to GitHub Pages

1. Create a GitHub repository named `nathan-counter`.
2. Push this repository to GitHub:

   ```bash
   git remote add origin https://github.com/<your-username>/nathan-counter.git
   git push -u origin main
   ```

3. In your repository on GitHub, go to **Settings → Pages**:
   - Set **Source** to **GitHub Actions** (uses `.github/workflows/deploy.yml`), or
   - Set **Source** to **Deploy from a branch** → `main` / `/ (root)`.
4. Your site will be live at `https://<your-username>.github.io/nathan-counter/`.
