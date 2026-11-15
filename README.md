# Malla — Educational Assessment Interface

An Arabic, right-to-left web interface for educational and psychological assessment teams supporting students with disabilities. The interface presents assessment workflows, performance measurement, reporting concepts, and guidance for users.

## Included interface

- Arabic landing and informational pages explaining the system and its objectives.
- Sign-in and registration screens.
- Student assessment and referral form screens.
- A dashboard interface, system-offerings page, and expandable FAQ.
- Responsive styling and a video-backed visual presentation.

## Technology and repository contents

The committed site is a compiled React application with React Router and utility-based CSS styling. This repository contains the deployment output, rather than the original development source or a package manifest.

```text
index.html                  HTML entry point
assets/index-*.js           Compiled application and dependencies
assets/index-*.css          Compiled styles
assets/heroBg-*.mp4          Background video
vite.svg                    Static asset
```

## Preview locally

Install Python 3, then serve the parent directory so the `/Malla/assets/` paths in `index.html` resolve:

```bash
git clone https://github.com/Hosaam-atta/Malla.git
python3 -m http.server 8000
```

Open `http://localhost:8000/Malla/`.

## Deployment and routing

GitHub Pages is enabled for this repository at https://hosaam-atta.github.io/Malla/.

The application uses hash-based routing, so navigation stays under `/Malla/` with routes such as `#/home` and does not need a server-side SPA fallback. The compiled HTML already points to `/Malla/assets/`. Preserve these asset paths when replacing the build.

The committed bundle represents frontend screens; no backend service or database is included in this repository.
