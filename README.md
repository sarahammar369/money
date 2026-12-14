# Money Library

A flat folder: every file sits next to index.html (no subfolders).

Files
- index.html: the whole app (learning library, trackers, quizzes)
- background.jpg: header background image
- icon-1024.png, icon-512.png, icon-192.png, apple-touch-icon.png: app icons
- manifest.webmanifest and sw.js: make it installable and usable offline (PWA)

Put it on GitHub (GitHub Pages)
1. Create a new repository and upload all these files to its root.
2. Settings > Pages > Deploy from a branch > main > / (root).
3. Open the https link GitHub gives you. On your phone, use "Add to Home Screen" / "Install app".

Turn it into an app package
- Easiest: pwabuilder.com with your GitHub Pages link (Android/iOS packages).
- Or wrap this folder with Capacitor.

Notes
- Your checks, expenses, subscriptions and assets are saved in the browser/app on that device only.
- The font loads from Google Fonts when online; offline it falls back to Georgia.
