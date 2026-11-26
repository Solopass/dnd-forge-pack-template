# Images

Put picture files for your entries here (PNG, JPEG, WebP, GIF or SVG; keep them small, a few hundred KB each).

Reference one from an entry with a relative path:

```json
"imageUrl": "./images/travelers-lamp.png",
"artCredit": "Art by Name, CC BY 4.0"
```

- `./images/x.png` is resolved by dnd-forge to the raw GitHub URL of this repo at the exact commit that was installed, so a pack stays consistent when you update it. `..` paths are refused.
- `https://` links to any web host also work, but pictures on other people's sites can disappear or block hotlinking. Prefer files in this folder. Plain `http://` (except localhost), `file:` and root paths like `/img/x.png` are dropped; the entry still imports, just without a picture.
- `artCredit` is optional (one line, up to 200 characters) and is shown under the picture. Use it for the artist and licence, and only include art you are allowed to publish.
- If a picture fails to load, the app shows the entry's initials instead.

This template does not ship `travelers-lamp.png`: the example item references it to show the syntax, and the app shows initials until you add the file.
