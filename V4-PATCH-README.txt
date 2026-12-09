ARC V4 — incremental patch for V3

Extract into the existing repository root, overwrite matching files, retain all other V3 files. Commit and push only if you have publication rights.

Changes: shared base-path / route normalization, disabling same-document view transitions for full-page static navigation, secondary-page client-render bootstrap using the original captured component data and dependencies, and a readable static fallback for every secondary route if native rendering fails. Home HTML and all media unchanged. The fallback is deliberately simpler than the original interactive layout.

Browser navigation was blocked by the execution environment; the actual native page rendering is not verified. Existing incomplete remote video limitations remain.
