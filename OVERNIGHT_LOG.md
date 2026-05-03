2026-05-03: Overnight pass — 5 fixes applied (Fix 3 SKIPPED). Commits: [2ea3d3e, 91a2569, 32f95df, 87d2be8, d0d9743].

Fix 1 (2ea3d3e): Palette migration — replaced bg-slate-*/amber with #0a0e1a base, #0d1117 panels, #1a2332 inputs; pulse-border animation updated to GFP green; Instrument Serif + IBM Plex Mono fonts added; arxiv notice → DAPI blue; progress bar → GFP green.

Fix 2 (91a2569): Overlay GFP-green — highlight rect color changed from amber #FBBF24 to GFP #4ade80 with glow drop-shadow; 0.4s cubic-bezier transition on SVG and rects.

Fix 3 (SKIPPED): No proximity-bbox fallback exists in this version of the codebase. PDFViewer has no mouseup/text-selection handler at all — there is nothing to remove.

Fix 4 (32f95df): STEP_TOURS expanded — added STEP_TOURS constant with 5 Socratic stops per each of the 8 reading steps; ReadingGuide "What to look for" section replaced with navigable guided-question card with dot pagination and prev/next controls; tour stop resets on step change.

Fix 5 (87d2be8): Figure Detective — added detectFigures() PDF scanner (looks for Figure N / Table N captions); FigurePanel component with GFP selection highlight and 3 mentor questions; right panel auto-switches to FigurePanel on Figures & Tables step; selecting a figure jumps the PDF to that page and draws a GFP highlight box.

Fix 6 (d0d9743): Score parsing — added stepScores state; after each non-initial AI response parse SCORE: tag case-insensitively (SCORE:GOOD, Score: Partial, etc); defaults to PARTIAL if absent with console warning; 8 per-step colored dots in header (green/amber/red/gray) with ring indicator on current step.
