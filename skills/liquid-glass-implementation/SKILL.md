---
name: liquid-glass-implementation
description: >-
  Implement Apple Liquid Glass design in macOS AppKit applications using NSGlassEffectView,
  NSGlassEffectContainerView, cornerRadius, tintColor, NSToolbar, hover tracking, and fluid
  merging animations. Activate whenever the user says "liquid glass implementation", asks for
  AppKit Liquid Glass design, or needs NSGlassEffectView / NSGlassEffectContainerView integration.
---

# Implementing Liquid Glass Design in AppKit

Implement Apple's **Liquid Glass** dynamic material in macOS AppKit applications—blurring underlying content, reflecting ambient color and light, responding to pointer interactions in real time, and smoothly merging neighboring elements.

> **Complete Reference:** See [appkit-liquid-glass.md](./references/appkit-liquid-glass.md) for the full source guide and complete Swift examples.

---

## Key AppKit Classes

1. **`NSGlassEffectView`** (`@MainActor class NSGlassEffectView: NSView`):
   Primary view that embeds UI inside a dynamic Liquid Glass surface. Always place content inside `glassView.contentView` rather than adding arbitrary subviews directly.
2. **`NSGlassEffectContainerView`** (`@MainActor class NSGlassEffectContainerView: NSView`):
   Container that batches multiple nearby `NSGlassEffectView` instances into shared rendering passes and enables fluid geometric merging within a configurable `spacing` threshold.

---

## Core Implementation Patterns

### 1. Basic `NSGlassEffectView` (`contentView` + Constraints)
- Instantiate `NSGlassEffectView(frame: ...)` (or Auto Layout).
- Assign your hosted view/control to `glassView.contentView = innerView`.
- Anchor constraints relative to `glassView.contentView` (after setting `contentView`, activate layout constraints against it).
- Set `glassView.cornerRadius = 16.0` to match component curvature and `glassView.tintColor = NSColor.systemBlue.withAlphaComponent(0.3)` for subtle semantic tinting.

### 2. Custom Interactive `NSGlassEffectView` / `NSButton`
- For custom controls (`NSButton` subclass with `isBordered = false`, `bezelStyle = .rounded`), insert `NSGlassEffectView` with `autoresizingMask = [.width, .height]` **below** content (`addSubview(glassView, positioned: .below, relativeTo: nil)`), or subclass `NSGlassEffectView` directly.
- Add an `NSTrackingArea` with `[.mouseEnteredAndExited, .activeInActiveApp]` (plus `.mouseMoved` for pointer-reactive `cornerRadius` or lighting adjustments).
- Animate tint changes cleanly on hover via `NSAnimationContext.runAnimationGroup { context in context.duration = 0.2; glassView.animator().tintColor = ... }` and restore `nil` on `mouseExited`.

### 3. Batching & Fluid Merging (`NSGlassEffectContainerView`)
- Configure `containerView.spacing = 40.0` (controls proximity distance where separate glass shapes begin merging; `0` default batches passes without distortion).
- Assign a container `contentView = holderView` (`autoresizingMask = [.width, .height]`), add child `NSGlassEffectView` instances inside `holderView`, and animate `glassView2.animator().frame` over `0.5s` (`CAMediaTimingFunction(name: .easeInEaseOut)`) inside `NSAnimationContext.runAnimationGroup` to trigger live merging.

### 4. Toolbar Glass Background
- Configure `window.toolbar = toolbar` (`NSToolbar`) and position an `NSGlassEffectView` across the top toolbar band (`autoresizingMask = [.width, .minYMargin]`) added to `window.contentView`.

---

## Mandatory Performance & Design Best Practices

1. **Always Batch Multiple Glass Views:** Wrap sibling `NSGlassEffectView` instances inside `NSGlassEffectContainerView` to cut rendering passes and improve GPU efficiency.
2. **Enforce Strict `contentView` Hierarchy:** Only children inside `NSGlassEffectView.contentView` are guaranteed proper glass composition and z-ordering—avoid adding arbitrary subviews directly onto `NSGlassEffectView`.
3. **Budget GPU Layers Strategically:** Liquid Glass carries significant GPU cost; reserve it for focal surfaces, toolbars, floating bars, and key interactive controls rather than every dense table row.
4. **Subtle Tints & Consistent Spacing/Radii:** Keep `tintColor` alpha subtle (`~0.2–0.3`) to preserve optical translucency, align `cornerRadius` with window/control geometry, and pick intentional `spacing` values for clean morph transitions.

---

## Upstream Apple Documentation References

- [AppKit: NSGlassEffectView](https://developer.apple.com/documentation/AppKit/NSGlassEffectView)
- [AppKit: NSGlassEffectContainerView](https://developer.apple.com/documentation/AppKit/NSGlassEffectContainerView)
- [Applying Liquid Glass to custom views](https://developer.apple.com/documentation/SwiftUI/Applying-Liquid-Glass-to-custom-views)
- [Landmarks: Building an app with Liquid Glass](https://developer.apple.com/documentation/SwiftUI/Landmarks-Building-an-app-with-Liquid-Glass)
