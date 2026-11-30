# Launch readiness

## Implemented

- The GitHub Pages build serves `index.html`, `manifest.json`, `sw.js`, and app icons from the repository root/`assets` tree.
- The service worker caches the app shell, relocated icons, and the English workspace-copy dictionary. After successful online requests it also caches the pinned CDN scripts/fonts and Tesseract recognition assets. OCR requires internet on first use; offline OCR is available only when the browser has cached every required asset.
- All 12 tool workspaces expose English labels, help text, and controls. The Bengali application generator and user-entered content stay in their original language.
- Normal tool records are local browser data. The vault encrypts its notes with AES-GCM; its four-digit PIN is not a high-assurance password.

## Validation status

Static HTML/JavaScript, JSON, asset-path, manifest, and JSDOM interaction checks have been run locally. A real browser/device install, offline-cache cycle, OCR first-run, and mobile permission-flow test has not been run; complete the relevant release checks below before production.

## Required before accepting real Pro payments

GitHub Pages is static hosting and cannot safely verify a bKash/Nagad Transaction ID or keep merchant credentials. The current UI intentionally fails closed: it does not display a placeholder recipient number, collect a fake proof, or grant lifetime Pro from client-side input. Its share/points rewards are local 24-hour trials and are not verified referrals.

Before enabling lifetime Pro, deploy an HTTPS server-side payment adapter and configure the frontend with its public endpoint. Keep provider secrets only in the server's secret store. The adapter must create a provider checkout, validate the provider's signed callback/webhook, independently verify the transaction amount and status, reject reused transaction IDs, and issue an entitlement only after server confirmation. Never trust a Transaction ID submitted by the browser alone. The static site should remain in the disabled state until that endpoint is configured and tested against the provider's sandbox and production account.

## Release checks

1. Enable GitHub Pages with **GitHub Actions** as its source.
2. Confirm the `Zuvo CI/CD Pipeline` checks pass on the pull request and on `main`.
3. Test install, offline shell, backup/restore, and permission fallbacks on Android and iOS over HTTPS.
4. Test the first online OCR run, then retry offline on the same device. Browser speech recognition can use the browser vendor's own service and may require a connection.
5. Configure and verify the payment adapter before announcing the one-time price as purchasable.
