MONO PWA — iPhone-only install package

Files:
- index.html: the app
- manifest.webmanifest: Home Screen app metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

To install on iPhone:
1. Upload these files to a static HTTPS host (for example, GitHub Pages).
2. Open the published HTTPS website in Safari on iPhone.
3. Tap Share → Add to Home Screen.
4. Enable “Open as Web App” if shown, then tap Add.

Important:
- A PWA needs to be hosted at an HTTPS URL before Safari can install it.
- This starter stores transactions in local browser storage on this iPhone. It does not sync to iCloud or a bank.
- Avoid clearing Safari website data unless you have exported your transactions.
