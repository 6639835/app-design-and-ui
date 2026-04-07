# Skill: Liquid Glass — Overview

**Source:** https://developer.apple.com/tutorials/data/documentation/TechnologyOverviews/liquid-glass.md  
**Applies to:** iOS 26+, iPadOS 26+, macOS 26+, tvOS 26+, watchOS 26+  
**Frameworks:** SwiftUI, UIKit, AppKit

---

## What is Liquid Glass?

Liquid Glass is Apple's new dynamic UI material introduced across all Apple platforms. It combines the **optical properties of glass** with a sense of **fluidity**, forming a distinct functional layer for controls and navigation elements.

Standard components from SwiftUI, UIKit, and AppKit — controls, navigation bars, toolbars — **automatically adopt** Liquid Glass when built with the latest Xcode SDK.

---

## Key Areas

| Area | Summary |
|---|---|
| **Adoption** | Rebuild with latest Xcode SDK to see changes; no full rewrite needed |
| **Controls** | Buttons, sliders, toggles automatically get Liquid Glass appearance |
| **Navigation** | Tab bars and sidebars float in the Liquid Glass layer |
| **App Icons** | Multi-layer icons with dynamic lighting and new appearance variants |
| **Custom Views** | Apply `glassEffect(_:in:)` / `UIGlassEffect` / `NSGlassEffectView` to custom elements |
| **Design Principles** | HIG guidance: hierarchy, harmony, consistency |

---

## Adoption Checklist (Quick Reference)

- [ ] Build with latest Xcode SDK and run on latest platform releases
- [ ] Remove custom backgrounds from bars, navigation, and split views
- [ ] Test with Reduce Transparency and Reduce Motion accessibility settings
- [ ] Apply `glassEffect` sparingly to custom controls only
- [ ] Redesign app icon with layers using Icon Composer
- [ ] Adopt semantic search tab APIs
- [ ] Use `GlassEffectContainer` when combining multiple custom glass elements

---

## WWDC 2025 Sessions

- Session 219
- Session 356
- Session 323
- Session 284
- Session 310

---

## Related Skills

- [`liquid-glass-adoption.md`](./liquid-glass-adoption.md) — Detailed per-area adoption guide
- [`liquid-glass-landmarks-sample.md`](./liquid-glass-landmarks-sample.md) — Sample code walkthrough (Landmarks app)
