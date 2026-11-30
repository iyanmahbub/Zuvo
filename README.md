# Zuvo — দৈনন্দিন স্মার্ট সমাধান

Zuvo is a single-page, client-side utility app for everyday tasks in Bangladesh. It is built with HTML, CSS and vanilla JavaScript and is deployable as a static GitHub Pages site.

## Run locally

Open `index.html` in a browser for the local tools, or serve the repository over HTTP to test PWA installation and service-worker caching. HTTPS (or localhost) is required for geolocation, device motion permissions, speech input and the encrypted vault.

## Privacy and feature notes

- The dashboard and all 12 tool workspaces support Bengali and English labels; generated Bengali applications remain in Bengali.
- Photos and calculations are processed in the browser. Ordinary records are stored in this browser's `localStorage`; use **ডেটা ব্যাকআপ** to export them.
- The PIN vault stores AES-GCM encrypted notes. A four-digit PIN is still weak against offline guessing; do not use it as a password manager for high-risk credentials. Losing the PIN means losing the notes.
- OCR uses Tesseract.js 5 and downloads its recognition assets on first use, so OCR is not guaranteed to work offline. Speech recognition and web fonts may also need a network connection or browser support.
- Pro's stated one-time price is informational only. No payment number or payment-verification service is configured. A Transaction ID must never be treated as proof of payment in this static client-only app. Share and points rewards are local 24-hour trials, not verified referrals.
- Area conversions use common Bangladesh estimates; local land records and measurements can differ.

## Deployment

`.github/workflows/ci-cd.yml` validates the static site and deploys the `main` branch to GitHub Pages. Enable GitHub Pages with **GitHub Actions** as the build and deployment source in repository settings. App icons and English workspace copy live under `assets/`; release blockers and payment-provider requirements are documented in [`docs/LAUNCH.md`](docs/LAUNCH.md).
