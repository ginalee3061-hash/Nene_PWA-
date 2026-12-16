# Field Archive · Memory Museum (PWA v2.0)

A tactile, hand-drawn Polaroid language-learning desk and personal memory museum built as an offline-ready Progressive Web App (PWA) for iOS and Android.

## What's New in v2.0
- **Home Desk & Camera**: Hand-drawn `card_front` hanging Polaroids, SVG pencil-jitter & noise-textured top rod, damped-spring Bezier `Type`/`Track` pull cords, live/pannable `camera.png` viewfinder with tactile `camera_button` shutter and standalone Polaroid print slide-out.
- **3-Round Vocab Expedition**: Stitched terracotta HUD + 3-node progress track, Expedition Logbook drawer, enlarged bottom U-arc self-assessment slider (drag/snap, double-tap to confirm, double-tap center to skip), Round I–III flow & unified Debrief.
- **After Effects–Style 3D Camera & Morphing Keepsake Celebration (~4.2s)**: 4-act `1100px` 3D perspective stage with smooth lerp camera rig, `"NENE • 3X"` diamond medallion morphing into the antique ticket-bookmark, slate-blue arch, `"ねね"` / `"네네"` plaques, `+35px` starbursts, brass diamond-lattice typewriter macro push-in, diagonal sheen, 3D perforated `COLLECT KEEPSAKE` stub, `-35px` fanning bookmarks, `-90px` celestial ring, and live pointer parallax.
- **Settings, 3-Tier Dynamic Fonts, Badges & Weekly Check-In Card**: Dynamic `EN / 日本語 / 한국어` 3-tier Google Fonts stack, `NENE APPROVED` stamp slam on congrats modal, 5 Collectible Badges, and a foldable Weekly Check-In Card exportable/shareable as PNG.
- **Custom Transitions & 3-Tier Button Physics**: 6 page/micro-interaction transitions, 3-tier button click physics (zero idle animations), and terracotta `icon_return.png` back tags across all screens.

## Deploy to GitHub Pages (HTTPS)
1. Unzip `field-archive-museum-github.zip` and push the contents of `field-archive-museum/` to your GitHub repository (e.g., `main` branch).
2. Open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → `main` / `/ (root)` → **Save**.
4. Open your HTTPS GitHub Pages URL on iPhone (Safari → Share → **Add to Home Screen**) or Android (Chrome → **Install App**).

## Updating the App Cache
Whenever you deploy further updates, bump `CACHE_VERSION` in `sw.js` (currently `field-archive-v2.0.0`). The Service Worker automatically clears old caches and refreshes active clients.
