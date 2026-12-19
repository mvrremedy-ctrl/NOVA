NOVA 4.0 PWA starter
====================

Files:
- index.html: NOVA app
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- icons/: app icons

IMPORTANT:
A service worker and installable PWA require HTTPS hosting (or localhost).
Opening index.html directly as a file will still run the app, but PWA install/offline
service-worker features will not activate.

To install on Android:
1. Publish this folder to an HTTPS static host (for example GitHub Pages).
2. Open the published URL in Chrome.
3. Use the Install button if shown, or Chrome menu ⋮ > Install app / Add to Home screen.

DATA WARNING:
Browser storage is separated by website origin. Notes saved in a local file/Acode preview
may not automatically appear on the hosted PWA. Before switching, export a NOVA backup
from Settings, then use Restore backup in the hosted version.

Weather requires internet. Notifications and background scheduling are limited by browser
and Android restrictions; this PWA starter does not provide guaranteed background alarms.
