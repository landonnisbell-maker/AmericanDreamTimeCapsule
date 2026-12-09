ARC V5 — experimental native client-side routing patch (apply to working V3 + V4)

Extract into repository root, overwrite matching files, preserve all existing files. Commit/push only with publication rights. Hard-refresh once after deployment.

Changes: full local Flight navigation responses generated from V4 bootstraps, consistent route hierarchies, native client navigation restored, captured original view transitions re-enabled, local route preloading and idempotent base path handling. All original assets remain unchanged.

Validation: JS syntax, route hierarchy, local chunk references and ZIP integrity. Live browser navigation could not be tested because the environment blocks browser navigation. This is an experimental native-router repair, not a verified permanent fix. Keep V4 for rollback. If a route fails, collect Console errors and the Network request for navigation/*.txt.
