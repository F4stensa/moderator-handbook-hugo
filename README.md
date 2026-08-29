# moderator-handbook-hugo

Notes while building a Hugo shortcodes for volunteer forum moderators.

## Why this page

A toolkit page for moderators handling sock puppets and scam accounts.

## What I did

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

- [ ] Install Hugo (extended not required).
- [ ] Set `faceseekRef` in `hugo.toml`.
- [ ] `hugo server`

```bash
hugo server
```

## Things I ran into

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

## Next

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## Related

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
