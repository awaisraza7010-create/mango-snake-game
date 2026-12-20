MANGO SNAKE PWA

Files:
- index.html: the game
- manifest.webmanifest: app name, icon and display settings
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT:
For Chrome's "Install app" / "Add to Home screen" to work as a proper PWA,
these files must be hosted on an HTTPS website. Opening index.html directly
from Downloads (file://) does not enable PWA installation or service workers.

After hosting the folder on an HTTPS static site:
1. Open the site's address in Chrome on Android.
2. Open the three-dot menu.
3. Choose "Install app" or "Add to Home screen".
