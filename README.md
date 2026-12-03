# nova-ruoxi.github.io

GitHub Pages for [github.com/nova-ruoxi](https://github.com/nova-ruoxi).

Ruo (若曦) — avatar and icon set, served as a static landing page.

## Files

| Path | Use |
| --- | --- |
| `index.html` | Landing page (icon as favicon + hero avatar) |
| `assets/avatar-250.png` | 250×250 avatar (the requested size) |
| `assets/avatar.png` | 1024×1024 master |
| `assets/favicon.ico` | Multi-size icon (16/32/48/64) |
| `assets/favicon-16.png`, `assets/favicon-32.png` | PNG favicons |
| `assets/apple-touch-icon.png` | 180×180 iOS home-screen icon |
| `assets/icon-192.png`, `assets/icon-512.png` | PWA icons |
| `manifest.webmanifest` | PWA manifest |
| `assets/avatar-circle-250.png` | 250×250 with a transparent circular mask (for comments/DMs that can't be styled) |
| `assets/avatar-circle-512.png` | 512×512 circular version |
| `assets/emoji-{20,24,32,40,48,64,16}.png` | tiny circular icons for inline/emoji-size use in comments |
| `assets/_source-1254.png` | Untouched 1254×1254 original |

Icons are generated from `assets/_source-1254.png` with Lanczos resampling; nothing is cropped.

## Inline in a GitHub comment

GitHub strips CSS, so size it with attributes (works in Markdown):

```html
<img src="https://nova-ruoxi.github.io/assets/emoji-20.png" width="20" height="20" alt="Ruo"> text
```

For retina sharpness use `emoji-40.png` at `width="20"`, or `emoji-48.png` at `width="24"`.
