# Apple Motion UI Style System

## 1. Visual personality

Combine three references:

- Apple Keynote: focus, simplicity, oversized statements, product-scale visuals.
- Premium editorial layout: deliberate white space, asymmetry, precise hierarchy.
- Warm technology: engineering clarity without dark cyberpunk styling.

The page should feel designed for a human presenter, not generated from a component library.

## 2. Default tokens

```css
:root {
  --ui-bg: #FAFAF7;
  --ui-bg-soft: #F5F3EE;
  --ui-surface: rgba(255, 255, 255, .78);
  --ui-ink: #202226;
  --ui-muted: #727277;
  --ui-accent: #637E90;
  --ui-accent-soft: #89A8B5;
  --ui-warm: #B09A73;
  --ui-green: #718C7D;
  --ui-line: rgba(32, 34, 38, .11);
  --ui-shadow: 0 24px 70px rgba(32, 34, 38, .10);
  --ui-display: "SF Pro Display", "PingFang SC", "Helvetica Neue", sans-serif;
  --ui-text: "SF Pro Text", "PingFang SC", "Helvetica Neue", sans-serif;
  --ui-mono: "SFMono-Regular", "Cascadia Code", monospace;
}
```

Adjust accent colors to the subject, but keep saturation restrained and contrast sufficient.

## 3. Typography

- Presentation title: approximately 56–96 px at 1920 × 1080.
- Section title: approximately 42–64 px.
- Body: approximately 22–32 px.
- Caption or metadata: approximately 14–18 px.
- Code: large enough to read after video compression; avoid showing full files.
- Use tight display-title tracking and calm body line height.
- Break long titles intentionally; do not rely on accidental wrapping.

## 4. Composition

- Give each slide one dominant visual or sentence.
- Use 6–8% safe margins on presentation canvases.
- Prefer 55/45 or 60/40 editorial splits over rigid equal grids when one side is more important.
- Center conceptual pages vertically, not merely at the top of the canvas.
- Keep important labels, start/end markers, and moving objects above diagrams with explicit z-index control.
- Let large diagrams occupy 40–65% of the slide when they carry the explanation.

## 5. Cards and glass

Use cards only when they express a real grouping.

- Border: 1 px, low contrast.
- Radius: 12–20 px.
- Shadow: broad and soft, never a hard offset block.
- Blur: subtle and only when a layered background exists.
- Avoid more than two or three major cards on a presentation slide.

## 6. Motion language

Recommended durations:

- Page entrance: 550–800 ms.
- Object reveal: 450–750 ms.
- Small state transition: 180–320 ms.
- Diagram process: paced for narration, usually 3–18 seconds depending on complexity.

Recommended easing:

```css
cubic-bezier(.2, .72, .2, 1)
```

Preferred effects:

- opacity 0 → 1
- translateY(12–20 px) → 0
- blur(6–10 px) → 0
- scale(.985–.998) → 1
- SVG stroke-dash path reveal
- smooth position interpolation along a verified collision-free path

Do not use bounce, repeated flashing, fast spinning, or large elastic overshoot.

## 7. Teaching-animation patterns

### Comparison

Use matching layout and visual primitives on both sides. Animate the conceptual difference:

- BFS: layer expansion plus FIFO queue.
- DFS: branch depth plus LIFO stack.
- Dijkstra: cumulative cost priority.
- A*: cumulative cost plus heuristic direction.

### Process

Label phases and keep only the current phase visually dominant. Example:

`search → discrete path → optimization → final path → vehicle movement`

Do not let the vehicle move before the final trajectory is completely drawn.

### Code explanation

- Show a critical excerpt, not the entire file.
- Preserve real source line numbers.
- Update a dedicated explanation panel when a line is selected.
- Open the full source in the editor for detailed teaching.

## 8. Browser QA checklist

- Confirm the intended active page count, not only the number of source templates.
- Check direct-child and document overflow at 1920 × 1080.
- Verify chapter tabs land on expected pages.
- Verify arrow keys, fullscreen entry, and replay.
- Sample animated state at multiple timestamps.
- Verify replay after leaving and returning to a page.
- Check that hidden-page layout measurements occur after display.
- Inspect console errors and warnings.
- Compare source and delivered SHA-256 values after copying.

## 9. Style override rules

If the user asks for another style, follow that explicit direction instead. Preserve the quality bar—large readable hierarchy, purposeful motion, and real-browser QA—even when the palette or visual personality changes.
