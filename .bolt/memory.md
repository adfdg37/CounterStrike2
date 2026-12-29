# Project memory

## Product intent & audience

- Single-page promotional landing site for Counter-Strike 2, aimed at CS2 fans/gamers.
- Sections: hero, game modes, maps, weapons.
- User expects a fully self-contained deliverable: site was exported/opened directly and must work standalone.

## Brand personality & voice

- Tactical, energetic, gamer-oriented tone; promotional/hype style fitting CS2 branding.

## Visual design & UX direction

- Dark tactical theme with orange accent (built-in favicon uses an orange crosshair motif).
- Smooth animations; responsive layout.
- Icons via lucide-react.

## Decisions, constraints & rationale

- Stack: Vite + React 18, TypeScript, Tailwind CSS; `@/` path alias for imports.
- framer-motion is used; pinned to a React 18–compatible version (v15+ targets React 19).
- Build configured to inline all JS/CSS/fonts/images into a **single self-contained HTML file** — rationale: browser blocks module scripts when the exported HTML is opened directly or moved without sibling assets, causing a blank screen.
- Favicon: replaced dead external icon link (404) with an inline SVG crosshair data URI.
- Avoid installing extra UI/icon packages (see `.bolt/prompt` for global instructions).

## Open questions & assumptions

- "Importation" blank screen was diagnosed as the standalone-file issue, not a code bug; confirmed via type-check, lint, build, and a Node-side render test. Assume user will verify the fixed single-file build.
- Assume single-file inline build remains the desired deployment format going forward; confirm if a normal multi-asset deployment (hosted) is preferred later (inline build increases file size).
- No authentication or secure storage involved in this project.