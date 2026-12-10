# ARC capture — GitHub Pages reference (v3)

Original creative work and website: Arc Marumo, https://www.arcmarumo.com/.
This is a static conversion of the supplied second browser capture, not an official Arc site, the original source repository, or a license to publish the original work. Keep it local for reference unless you have the rights to publish its content, assets and code.

## Local preview (Windows)

Extract the ZIP, then double-click PREVIEW-LOCAL.bat if Python is installed. It opens http://localhost:8000/ and serves the files using Python's built-in static HTTP server. Leave the terminal open until finished. If Python is not installed, use another static file server. Do not double-click index.html; dynamic imports require HTTP.

## GitHub Desktop / Pages (when you have publication rights)

Copy the extracted contents into the repository root, not an extra enclosing folder. Include `.nojekyll` and `_next`. Commit, push, then enable Pages in Settings > Pages > Deploy from a branch > main > / (root). No npm install or build step is required. Paths are adapted to a repository subpath. If replacing a previous version, remove the old site files first (do not remove .git).

## Conversion details

- Source: ARC-CAPTURE-20261209-143115-494.zip. 278 captured resources, 41,470,469 saved bytes. Original captured compiled client code, CSS, WebGL carousel, textures, page payloads and graphics retained where available.
- Nine static entry pages: home, Profile and all seven captured project routes. The captured RSC payloads are kept in `flight/`, used to reconstruct page bootstraps. Original site navigation has been adapted to full page loads rather than server-driven transitions. `archive-compat.js` adapts asset URLs and fetches to static paths.
- Six complete MP4 files are included. Seventeen videos were only partly captured; these retain original remote playback URLs. They need internet access and can fail if the source moves or blocks playback. No broken partial MP4 files are included.
- One uncaptured non-WebGL chunk has a simple replacement fallback; a next-project chunk reference was relinked to the captured equivalent. Missing responsive glass variants reuse the recorded glass. Fonts are substituted with system fonts and not included. Analytics scripts, browsing logs and session recording are omitted.
- This is not a fully offline capture or editable upstream source. A few assets may still be missing if the browser never requested them. Server source and uncaptured dynamic responses cannot be recovered from the archive.

## Validation

All bundled JS files pass node --check. All ten static route files and mapped local asset paths exist. The six MP4 files cover complete recorded byte ranges. Browser navigation was blocked by the execution environment, so actual rendered WebGL, hydration, project navigation and GitHub deployment remain unverified. This is a best-effort port, not a guarantee of pixel-identical functionality.

See `capture-status.json` for the captured route and video inventory.

## V3 startup correction

Normalized Turbopack chunk registration and lookup keys to the same repository-prefixed URL pathname, including absolute URLs assigned by archive-compat.js and relative script URLs in the HTML. Added startup error diagnostics after 30 seconds and a file:// warning. This repairs a concrete mismatch in the captured compiled loader; actual browser rendering remains unverified in this environment.
