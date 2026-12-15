# Field Archive · Memory Museum (PWA)

A tactile, hand-drawn Polaroid language-learning desk and personal memory museum built as an offline-ready Progressive Web App (PWA) for iOS and Android.

## Features
- **Dual-Track Film-Drying Curtain** with 60fps S-curve soft-rope spring physics, hand-drawn ring squash/stretch, and braking motion lines.
- **Darkroom Retro Camera (`FIELD · 35`)** with viewfinder switching, photo upload, mechanical top film ejection, 3D flippable grid-paper diary, and slow chemical developing.
- **Paper-Feed Typewriter Mode** (`bg_type.jpg`) with AE-style upward platen paper feed on `Enter`.
- **Word 3-Stage Physical Tests** (hold photo to record, washi tape blind typing & peel, perforated ticket stub AI check).
- **Scene Practice & AE 3/3 Mastery Celebration** (watercolor overlap highlight, minimal AI review, fullscreen Trim Path celebration).
- **Exhibition Pass (`EXHIBITION PASS · NO. 03`)** with 3D pointer-tilt inspection and physical wooden-handle stamping ritual.
- **Architectural Horizontal Memory Museum** with 60fps walking inertia and live 3-frame curation.
- **Global Disney 12-Principles Button Physics** (anticipation, squash & stretch, follow-through, and hand-drawn secondary spark bursts).

## Deploy to GitHub Pages (HTTPS)
1. Push this repository to GitHub.
2. Open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → `main` / `/ (root)` → **Save**.
4. Open your HTTPS GitHub Pages URL on iPhone (Safari → Share → **Add to Home Screen**) or Android (Chrome → **Install App**).

## Updating the App Cache
Whenever you deploy updates, bump `CACHE_VERSION` in `sw.js` (for example `field-archive-v1.0.1`). The Service Worker automatically clears old caches and refreshes active clients.
