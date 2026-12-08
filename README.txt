SLOPE CHROMEBOOK WEB APP

Files:
- index.html: your original Slope game, with PWA support added
- manifest.json: app name, display mode, and icons
- service-worker.js: offline caching for the app shell
- icon-192.png and icon-512.png: home-screen icons

IMPORTANT:
This is a PWA package, not yet an installed Chromebook app. It must be hosted over HTTPS (for example, GitHub Pages) before Chrome can offer installation.
The game HTML is large because the Unity WebGL content is embedded in it. Keep the file intact.
