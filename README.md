# The Tree

A glowing, animated tree where every leaf hides a line. Tap a leaf, a line appears.

## Files in this folder
- `index.html` — the app itself
- `manifest.json` — makes it installable (app name, icon, colors)
- `sw.js` — lets it work offline once installed
- `icons/icon-192.png`, `icons/icon-512.png` — the app icon

Keep all of these in the **same folder**, with `icons/` as a subfolder — don't rename or move them, since they reference each other by relative path.

## Put it on GitHub
1. Create a new repository (e.g. `the-tree`).
2. Upload all the files above, keeping the same folder structure.
3. Go to **Settings → Pages**, set source to the `main` branch, root folder.
4. GitHub gives you a link like `https://yourname.github.io/the-tree/`.

## Install it on your Android phone
1. Open that link in **Chrome** on your phone.
2. Tap the **⋮** menu → **Add to Home screen** (Chrome may also show this automatically as a banner).
3. It'll drop an icon on your home screen that opens full-screen, like a real app — no browser bar.

## Adding more lines later
Open `index.html`, find the `quotes` array near the top of the `<script>` section — it's clearly marked. Add a new line as a new entry in the list, save, and re-upload. A new leaf appears automatically; you don't need to touch the layout, it spaces itself out on its own.
