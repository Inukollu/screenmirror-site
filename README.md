# screenmirror-site

Website and published downloads for **ScreenMirror** — Windows screen mirroring
to a browser over WebRTC.

- Website: <https://screenmirror.inukollu.in/>
- Support: <https://screenmirror.inukollu.in/support/>
- Privacy: <https://screenmirror.inukollu.in/privacy/>
- Windows Package Manager: `winget install Inukollu.ScreenMirror`

ScreenMirror is proprietary software. This repository holds its public website
and the released installers.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page and download |
| `support/` | Support and troubleshooting |
| `privacy/` | Privacy notice |
| `styles.css` | Single stylesheet |
| `assets/` | Logo |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serve files as-is, without Jekyll |

Static HTML and CSS, served by GitHub Pages from `main`. There is no build step.

## Releases

Installers are published as **release assets**, never committed to this
repository — GitHub Pages is capped at 1 GB, and a committed binary is permanent
in git history. Releases are published automatically by the build pipeline.

Published releases and their assets must not be deleted, renamed, or re-uploaded
with different content: each published package manifest pins an exact asset URL
and its SHA-256, and altering either breaks installation for everyone.

© 2026 Vasu Inukollu. All rights reserved.
