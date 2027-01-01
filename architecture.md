# Architecture — Aaditya Sharma Portfolio

Static single-page portfolio (no backend, no database). Served from project root on port 3000 via `python3 -m http.server`. Published as static output (build command `true`, output directory `.`).

## Design Movement
Minimal dark, reference-led: near-black canvas, white type, generous whitespace, centered hero with a circular LinkedIn profile photo — matching the user's `/minimal` reference, refined and tightened.

## Core Principles
- Minimal first: one accent glow, hairline borders, no decorative clutter.
- Photo as the hero anchor: round-cropped LinkedIn portrait, centered, with a soft ring/glow and availability dot.
- Typography-led hierarchy: huge name, quiet eyebrows, muted body copy.
- Honest content: only sourced facts (LinkedIn profile, GitHub profile/repos, previous portfolio).

## Color Philosophy
True black `#060607` background with `#0d0e10` panels and white text. Pure grayscale: white/gray lines, borders and highlights only (no blue). Availability green is used sparingly for the status dot only.

## Layout Paradigm
Centered single-column flow (max-width ~1080px): nav → centered hero (photo in between, name, tagline, CTAs) → stat strip → About → Technical Arsenal (3 columns) → Journey timeline → Selected Works (2-column typographic cards) → Credentials → Contact footer. Sticky minimal top nav.

## Signature Elements
- Circular portrait with concentric ring + soft white halo.
- Eyebrow labels in tracked uppercase (`ABOUT`, `TECHNICAL ARSENAL`, …) like the reference.
- Hairline dividers and index numbers (`01`, `02`…) on project cards.

## Interaction Philosophy
Quiet and fast: gentle fade/rise on scroll, subtle card lift + border brightening on hover, photo ring breathes once on load. No carousels, no heavy animation. Respects `prefers-reduced-motion`.

## Animation
IntersectionObserver reveal (opacity + 14px rise, staggered by section), hero elements fade in on load. CSS-only transitions otherwise.

## Typography System
Plus Jakarta Sans (700/800) for display headings — chosen for a cleaner, more interesting yet highly readable look — with Inter for body/UI. 1.6–1.7 line-height on paragraphs.

## Brand Essence
"Aaditya Sharma — Full-Stack Developer building fast, functional, beautifully crafted web experiences." Adjectives: minimal, capable, in-progress.

## Brand Voice
Direct and warm. Example lines: "Let's build something amazing together." / "Code is my craft, the web is my canvas."

## Wordmark & Logo
`AS.` monogram in Plus Jakarta Sans at top-left; favicon/logo uses the profile portrait crop.

## Signature Brand Color
White `#e9e9e9` on black (grayscale only).

## Content sources
- Current portfolio: aadityasharma.vercel.app (tagline, location, GitHub, project links)
- LinkedIn: linkedin.com/in/aaditya-sharma-73776b391 (headline, about, education, certifications, follower/connection counts, profile photo via unavatar by exact slug)
- GitHub API: github.com/Aadityasharma1-programmer (19 repos, descriptions, avatar as photo fallback)
