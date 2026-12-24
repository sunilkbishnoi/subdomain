# subdomain

Static tools hosted on Vercel.

- `/` — directory of available tools
- [`/directory.html`](./directory.html) — same directory page
- [`/cyberkit.html`](./cyberkit.html) — security workbench
- [`/pass_analyzer.html`](./pass_analyzer.html) — password strength analyzer

Custom hosts:

- `project2.sunilbishnoi.in` serves PassGuard
- `project3.sunilbishnoi.in` serves Cyberkit

The directory lives at `directory.html` rather than `index.html` so Vercel can still apply the host rewrites for `/`. A root `index.html` would take filesystem precedence and hide those rewrites.
