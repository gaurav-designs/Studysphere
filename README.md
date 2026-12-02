# StudySphere
Responsive student learning hub with a basic installable PWA setup.

## Publish
1. Create a GitHub repository named `StudySphere`.
2. Upload the CONTENTS of this folder to the repository root (not the outer folder).
3. GitHub → Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Open the HTTPS GitHub Pages URL in Chrome on Android.
5. Use Chrome `⋮` → `Install app` or `Add to Home screen` when offered.

## Structure
- `index.html`: homepage
- `css/`: main and responsive styles
- `js/`: platform data, search, navigation, PWA install and app logic
- `platforms/`: reserved folders for platform-specific pages
- `resources/`: reserved for student resource pages
- `components/`: reusable UI components
- `android/`: reserved for a future Capacitor Android project
- `assets/icons/`: PWA app icons

## Notes
- The listed buttons open official/public websites or app listings. They are not alternate mirror servers.
- Add only verified and authorized links. Do not redistribute paid course material or bypass platform access restrictions.
- Chrome controls whether and how the PWA install option appears. HTTPS, a valid manifest and service worker are required; UI varies by device/version.
- This PWA is not itself a signed APK. APK packaging can be added as a separate Android build stage.
