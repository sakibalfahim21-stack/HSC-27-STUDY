HSC 27 Study OS — PWA package

Files:
- index.html: your study tracker
- manifest.webmanifest: installable app metadata
- sw.js: offline caching service worker
- icons/: app icons

IMPORTANT:
A PWA must be hosted on HTTPS to install as a home-screen app. Opening index.html directly from Downloads will not enable installation or service-worker offline support.

Recommended free hosting: GitHub Pages.
After publishing, open the HTTPS GitHub Pages URL in Chrome on Android:
1. Open the site.
2. Tap Chrome ⋮ menu.
3. Choose "Install app" or "Add to Home screen".
4. Confirm. The HSC 27 icon will appear on your phone.

The app itself does not include an OpenAI API key or a private backend.
