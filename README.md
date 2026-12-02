# Nathan's Counter

A minimalist, distraction-free counter web app (`nathan-counter`) supporting exact integer precision from `-1,000,000,000,000` to `1,000,000,000,000` (1 Trillion), packaged for GitHub Pages.

## Features

- Exact integer counting up to 1 Trillion (with optional negative values)
- Multiple saved counters with independent themes, step sizes, and goals (`localStorage`)
- Inline click-to-edit values with shorthand parsing (`10k`, `2.5m`, `500b`, `1t`)
- Quick step multiplier pills (`+1`, `+100`, `+1K`, `+1M`, `+1B`, `+100B`) and press-and-hold acceleration
- Keyboard shortcuts (`Space`/`↑`/`→`/`+`, `↓`/`←`/`-`, `R`, `S`, `M`) and subtle Web Audio sound effects
- 8 built-in color themes and responsive mobile/desktop layouts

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
