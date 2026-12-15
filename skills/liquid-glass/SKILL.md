---
name: liquid-glass
description: >-
  Shortcut slash command for AppKit Liquid Glass Implementation (NSGlassEffectView,
  NSGlassEffectContainerView, fluid merging, tintColor, toolbar, and hover tracking). Trigger via
  /liquid-glass or when user says "liquid glass implementation".
---

# /liquid-glass — AppKit Liquid Glass Implementation

Read and follow the complete AppKit Liquid Glass guide in [SKILL.md](../liquid-glass-implementation/SKILL.md) and [appkit-liquid-glass.md](../liquid-glass-implementation/references/appkit-liquid-glass.md) when present.

## Quick Rules

- Use `NSGlassEffectView` for single glass elements, assigning hosted views strictly to `glassView.contentView` (never arbitrary direct subviews for z-order reliability).
- Wrap sibling glass views in `NSGlassEffectContainerView` with tuned `spacing` (e.g. `40.0` to merge, `0` to batch GPU passes without distortion) and animate `animator().frame` via `NSAnimationContext.runAnimationGroup`.
- Customize subtly with `cornerRadius` and low-alpha `tintColor` (`~0.2–0.3`), drive hover/pointer responsiveness with `NSTrackingArea` + `.animator()`, and limit glass usage strictly to high-value chrome (`NSToolbar`, floating controls, primary actions).
