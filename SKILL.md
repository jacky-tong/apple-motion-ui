---
name: build-apple-motion-ui
description: "Build or restyle HTML/CSS/JavaScript interfaces, interactive presentations, technical courseware, landing pages, demos, and visualization UIs in this user's preferred Apple Keynote × premium editorial style: warm light backgrounds, oversized typography, large visuals, and purposeful narrative animation. Use by default whenever this user asks to create, redesign, beautify, or improve a UI, HTML page, presentation webpage, or interactive teaching artifact, unless the user explicitly requests another visual direction."
---

# Build Apple Motion UI

Create interfaces that feel like Apple Keynote, a modern architecture magazine, and a warm premium technology presentation—not a generic website template or dashboard.

## Start with the artifact type

- For an HTML presentation or teaching page, treat every viewport as a 16:9 slide with one dominant idea.
- For a normal web application, keep the Apple visual language but preserve task density, navigation clarity, and standard interaction patterns.
- For a style-only redesign, preserve all content, order, images, data, and behavior. Prefer a theme override layer and verify content hashes when practical.

Read [references/style-system.md](references/style-system.md) before creating or substantially restyling an interface. Reuse [assets/apple-motion-base.css](assets/apple-motion-base.css) when its tokens and motion primitives fit the artifact.

## Apply the visual direction

- Use warm white, off-white, and soft gray as dominant surfaces: `#FFFFFF`, `#FAFAF7`, `#F5F3EE`.
- Use charcoal text and restrained desaturated blue or blue-gray accents.
- Use large display typography, short supporting copy, generous negative space, and a strong focal point.
- Make diagrams, images, code, and core demonstrations large enough to read in a 1920 × 1080 recording.
- Use glass effects lightly: translucent white, thin borders, soft shadows, and subtle blur. Avoid stacking many cards.
- Favor asymmetrical editorial composition, clean alignment, and deliberate spacing over repeated equal-sized tiles.

## Make motion explain the story

- Use motion to reveal causality, process, state, or comparison.
- Prefer `Fade In`, `Slide Up`, `Blur to Clear`, subtle `Scale`, path drawing, mask reveal, and smooth object travel.
- Encode complex demonstrations as named phases such as `search → raw path → optimize → ready → fly`.
- Keep transitions smooth and calm. Avoid bounce, flash, constant rotation, aggressive parallax, and decorative motion without teaching value.
- When comparing two algorithms or concepts, give both sides the same visual grammar and animate their actual difference.

## Avoid the unwanted look

- Do not use cyberpunk, neon, dark-tech defaults, or large blue-purple gradients.
- Do not create dashboard card soup, excessive pills, uniform SaaS tiles, or generic AI landing-page sections.
- Do not use random stock illustrations, decorative 3D blobs, or motion that competes with narration.
- Do not shrink text to fit. Reduce density, split pages, or enlarge the focal visual instead.

## Engineer presentation behavior

- Centralize colors, typography, spacing, shadows, and durations with CSS variables.
- Keep content, theme, and interaction logic separate.
- For page-based HTML, support arrow-key navigation; add `F` for fullscreen and `R` for replay when appropriate.
- Initialize Canvas, SVG path following, and pixel-dependent animation only after the page is visible. Hidden elements may report zero dimensions.
- Restart page-local animation when re-entering the page and cancel stale animation frames.
- Keep the artifact self-contained when offline presentation reliability matters.

## Validate before delivery

1. Test in a real browser at 1920 × 1080.
2. Traverse every page or major state and check clipping, overflow, centering, and minimum readable text size.
3. Exercise every control, keyboard shortcut, slider, replay action, and code-line explanation.
4. Inspect animation at start, middle, and end; prove moving objects change position rather than only checking CSS declarations.
5. Check browser console errors and early initialization failures.
6. If only the theme should change, compare the original and redesigned content structure or body hashes.
7. Report what was verified and distinguish harmless browser behavior from artifact defects.

## Default quality bar

The result should be warm, bright, minimal, professional, and technological without feeling cold. Each presentation page should look intentional when captured as a standalone screenshot, while the full sequence should remain easy to narrate and operate.
