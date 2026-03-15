# AGENTS.md

## Cursor Cloud specific instructions

This is a **static website** (pure HTML/CSS/JS) with no build system, no package manager, and no dependencies to install.

### Running the dev server

Serve files with any static HTTP server from the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser. See `README.md` § "Quick Start" for alternatives.

### Key caveats

- **No lint, test, or build commands exist.** There is no `package.json`, no test framework, and no linter configured. Validation is manual (browser-based).
- **p5.js is loaded from CDN** (`cdnjs.cloudflare.com`). The landing page (`index.html`) requires internet access for the particle animation to work.
- **Directories with spaces** — asset directories like `iCloud Photos from OP OP/` contain spaces; always quote paths when referencing them in shell commands.
- **Videos are large** — the `videos/` directory contains several MP4/WebM files. The hero video referenced in `play.html` is `videos/syxy-hero-new.mp4`.
