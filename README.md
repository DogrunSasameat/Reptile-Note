# REPTILE NOTE v0.4.46 - mobile update fix

This package is based on v0.4.45 and includes a Service Worker update fix.

Changes:
- Bumped the Service Worker cache name to reptile-note-v46.
- Activates the new Service Worker immediately and claims open clients.
- Uses network-first fetching for index.html and the web manifest, with an offline cache fallback.
- Registers sw.js with updateViaCache:none and requests an update on app startup.

Deployment:
1. Replace the GitHub Pages files with the contents of this ZIP.
2. Keep the same site path and existing Supabase configuration/secrets.
3. On mobile, close all REPTILE NOTE tabs and reopen the app. If installed to the home screen, close it fully and launch it again.

No Supabase API changes are included in this package. No user data is deleted or migrated.
