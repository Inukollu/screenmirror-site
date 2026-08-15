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
| `index.template.html` | **Source** of the landing page |
| `index.html` | **Generated** — rendered from the template at release time |
| `support/` | Support and troubleshooting |
| `privacy/` | Privacy notice |
| `styles.css` | Single stylesheet |
| `assets/` | Logo |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serve files as-is, without Jekyll |

Static HTML and CSS, served by GitHub Pages from `main`.

**Edit `index.template.html`, not `index.html`.** The landing page publishes the
current version, download URL, installer size, and SHA-256, all of which change
with every release. Rather than being hand-edited — where a stale checksum would
quietly tell people a good download was corrupt — those values are tokens:

| Token | Example |
| --- | --- |
| `__VERSION__` | `0.2.1` |
| `__RELEASE_DATE__` | `15 August 2026` |
| `__INSTALLER_URL__` | full download URL for the version |
| `__INSTALLER_FILE__` | `ScreenMirror-0.2.1-win-x64.msi` |
| `__INSTALLER_SIZE__` | `85.9 MB` |
| `__SHA256__` | installer checksum |

The release pipeline renders the template into `index.html` and commits it in the
same run that publishes the release, so the page and the installer can never
disagree. The other pages carry no release-specific values and are edited
directly.

## Releases

Installers are published as **release assets**, never committed to this
repository — GitHub Pages is capped at 1 GB, and a committed binary is permanent
in git history. Releases are published automatically by the build pipeline.

Published releases and their assets must not be deleted, renamed, or re-uploaded
with different content: each published package manifest pins an exact asset URL
and its SHA-256, and altering either breaks installation for everyone.

© 2026 Vasu Inukollu. All rights reserved.
