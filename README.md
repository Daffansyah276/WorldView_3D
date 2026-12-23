# WorldView 3D

Interactive dark-themed globe explorer built with React, Vite, and `react-globe.gl`.

## Requirements
- Node.js 18+ (Node.js 20 LTS recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Included in this starter
- Interactive 3D Earth: drag to rotate, scroll to zoom.
- Searchable location directory with sample camera locations.
- Selectable map markers and focus animation.
- Camera details panel and coordinates.
- Responsive dark dashboard layout.
- Link to OpenStreetMap for selected coordinates.

## Important: CCTV playback
The included locations are **directory/demo markers**, not verified live CCTV streams. No live video is fabricated. To enable playback, use a camera feed whose provider explicitly allows public viewing and embedding. Add its verified URL and provider metadata to the camera data, then implement the appropriate player:
- HLS (`.m3u8`): use `hls.js` where the provider permits browser playback.
- Embed: use the provider's official iframe embed URL.
- YouTube: use the official YouTube embed URL when the live stream is public and embedding is enabled.

Do not bypass authentication, access controls, or provider restrictions. Some public CCTV portals block embedding or require an official API.

## Where to edit camera locations
Edit the `CAMERAS` array at the top of `src/App.jsx`. Each item has:
`id`, `city`, `place`, `country`, `lat`, `lng`, `type`, `status`, and `detail`.

## Globe assets
The starter loads public sample Earth textures from the `unpkg.com/three-globe` example asset directory. For production, download and host approved texture assets locally for reliability.
