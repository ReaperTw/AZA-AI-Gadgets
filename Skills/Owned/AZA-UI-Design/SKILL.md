---
name: AZA-UI-Design
description: Use for new site or app visual direction, major redesigns, UI style extraction from screenshots or URLs, web research on patterns or palettes, requested UI mockups, and editable Canva designs. Skip routine UI fixes and additions that follow existing styles.
license: MIT
metadata:
  author: Azazel
  version: "1.0.1"
---

# AZA-UI-Design

Honor the requested deliverable and explicit constraints first. The architect's art direction controls palette, layout and type over generated images. For Canva, prepare the brief below at canvas size and follow [canva.md](canva.md) exclusively.

## Choose the lightest sufficient path

For project work, inspect the nearest design guide or DESIGN.md, theme tokens and one comparable component. Use existing conventions first, then supplied references for open decisions, then web research for remaining gaps. A reference explicitly designated as the new direction supersedes old styling within scope.

- **Reuse.** For copy, spacing, color tweaks, responsive fixes or additions like a dialog or page using established patterns, implement directly and verify the affected states. Skip research, generation and new design files.
- **Extract.** When given a screenshot, URL, product or design file, inspect it as described below. A complete design goes straight to implementation. A style sample guides only the relevant decisions.
- **Research.** When asked for inspiration or when a substantial design lacks direction, investigate the unresolved questions below. A palette request alone ends with a palette.
- **Mock up.** Generate before coding when defining a new site or app's visual identity, a major redesign or a visually distinctive primary page without a complete design. Size alone does not qualify. Explicit requests to generate or skip a mockup override these defaults at any scale.

For analysis-only tasks, return the requested findings and stop before generation, code or project writes unless requested.

## Extract a style

Inspect visible evidence and available CSS. Identify semantic colors (background, surface, text, accent, borders and states), type hierarchy, spacing, radius, shadows, grid, component patterns and responsive behavior where visible. Map each relevant observation to an existing token or propose a named value. Label screenshot estimates and unknown fonts or states. Distinguish observed values from accessibility adjustments. Return only the requested dimensions.

## Research a design decision

Search by product category, user task and device. Inspect relevant public examples, usually two or three. Try Mobbin or Page Flows for flows, Refero or Land-book for layouts, Godly or Awwwards for art direction, Coolors or Realtime Colors for palettes, and Radix or shadcn/ui for component behavior. Switch sources if access is restricted. Keep private project data out of queries.

Link each inspected example to a concrete choice and explain what fits this project. Synthesize one direction. For palettes, give role-based values and verify contrast on actual foreground/background pairs. If browsing fails, flag the gap and distinguish local suggestions from evidence.

## Brief and mockup

Specify screen and viewport, real localized content, direction and palette, reusable components and constraints, and UI state. Use the host image generator (e.g. `generate_image` or `image_gen`) for a flat screenshot per representative screen. Pick one of at most two variants. Request text-free assets separately when needed. Save the selection to `design/mockups/<screen>.png`. If required generation fails, report the error and stop that branch. For concept-only work deliver the image and stop.

Inspect the selected mockup. Record screen-specific layout, type, colors, spacing, radii and component reuse in `design/mockups/<screen>.md`, referencing shared tokens.

## Implement and verify

Use real components and accessible interactions. Check the affected viewport, narrow layout, keyboard focus and relevant states. For a mockup, compare a background browser screenshot at the same viewport side by side in `design/mockups/<screen>-compare.png`. Correct layout, hierarchy and color differences for up to two rounds. Deliver paths and explain remaining differences or unverified checks.

When adopting reusable design decisions, update the existing project design guide or create `DESIGN.md` at the project root if none exists. Capture only durable choices, including token mappings, typography, spacing, radii, component and layout principles, pitfalls and reference links. Preserve unrelated guidance and link to code for authoritative values. Keep one-off changes and rejected options out.
