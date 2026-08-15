# screenmirror-site

Public home of **ScreenMirror** — Windows screen mirroring to a browser over WebRTC.

- Website: <https://screenmirror.inukollu.in/>
- Downloads: [Releases](https://github.com/Inukollu/screenmirror-site/releases)
- Support: [Issues](https://github.com/Inukollu/screenmirror-site/issues)
- Windows Package Manager: `winget install Inukollu.ScreenMirror`

ScreenMirror is proprietary software. Its source is not public. This repository
holds the public website and is the published distribution point for the signed
release artifacts referenced by the
[winget-pkgs](https://github.com/microsoft/winget-pkgs) manifests for
`Inukollu.ScreenMirror`.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page and download |
| `privacy/` | Privacy notice |
| `styles.css` | Single stylesheet for both pages |
| `assets/` | Logo |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serve files as-is, without Jekyll |

Static HTML and CSS, served by GitHub Pages from `main`. There is no build step.

## Releases

Installers are published as **release assets**, never committed to this
repository — GitHub Pages is capped at 1 GB, and a committed binary is permanent
in git history. Each winget manifest pins the exact versioned asset URL and its
SHA-256, so published releases and their assets must not be deleted, renamed, or
re-uploaded with different content.

© 2026 Vasu Inukollu. All rights reserved.
