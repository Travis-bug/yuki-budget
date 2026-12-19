# Yuki's Budget (private view)

A password-locked copy of Yuki's Budget. The page content is encrypted; it only opens with Yuki's password. Yuki types everything in herself (shifts, deposits, spending, bills and cards); nothing is read from email or other apps.

- `src/app.html` is the app's page source (the same HTML as the Claude artifact), with a `<!--SNAPSHOT-->` marker where the build puts the data.
- `build/build.mjs` rebuilds `index.html` from that source and an export of the app's data, and locks it with StatiCrypt. It skips the rebuild when nothing changed (`.build-hash`).
- `build/sync.mjs` reads edits saved from the locked page (`edits.json`, encrypted) so they can be copied into the app. Only Yuki's own settings and her five lists (shifts, cheques, bills, expenses, extras) are accepted.
- Editing on the locked page needs a GitHub key with write access to this repo on that device; without one it is view-only.
