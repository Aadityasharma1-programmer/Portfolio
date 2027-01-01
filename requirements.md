# Requirements — Aaditya Sharma Portfolio (minimal rebuild)

## User request
Improve the existing portfolio at aadityasharma.vercel.app using the current resume/LinkedIn profile, add the LinkedIn profile picture inside a round circle in the middle (hero), in the style of the `/minimal` reference at portfolio-weld-seven-xh657n44zn.vercel.app — minimal, dark background — and make it even better while staying minimal.

## Requirements
- Minimal dark design modeled on the reference: black background, white type, centered hero, sections About / Technical Arsenal / Journey / Selected Works / Coding Performance / Contact.
- Circular LinkedIn profile photo centered in the hero ("in between"), with graceful fallback to the GitHub avatar crop if the photo ever fails to load.
- Content refreshed from LinkedIn + GitHub (not just the old site): KIET B.Tech IT '28, AWS Certified Cloud Practitioner, 600+ DSA problems, 935 LinkedIn followers, 19 GitHub repos, newest projects (CodeFusion, Krikbuzz, HireSense AI, Wi-Fi Radar, GitHub MCP Server, SensorNet).
- Keep real links: GitHub profile + repos, LinkedIn profile.
- No invented facts: no job titles (LinkedIn lists none), no email/handle that isn't sourced, no fake project screenshots — project cards are typographic.
- Fast, accessible single page: semantic HTML, alt text, focus states, reduced-motion support, works on mobile.
- Static hosting only; no backend/database needed.

## Out of scope
- Replacing the live Vercel domain (user deploys the new build themselves or publishes here).
- A downloadable resume PDF (none was attached or found on the current site; LinkedIn content is used instead).
