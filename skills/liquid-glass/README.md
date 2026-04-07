# Liquid Glass Skills Index

Apple's Liquid Glass design system — reference skills for AI agents working on iOS/iPadOS/macOS/tvOS/watchOS UI.

**Platform requirement:** iOS 26+, iPadOS 26+, macOS 26+, tvOS 26+, watchOS 26+  
**Build requirement:** Xcode 26+, latest SDKs

---

## Skills

| File | Role | When to Use |
|---|---|---|
| [`liquid-glass-overview.md`](./liquid-glass-overview.md) | Overview + checklist | Starting point; quick orientation |
| [`liquid-glass-adoption.md`](./liquid-glass-adoption.md) | Detailed adoption guide | Adopting Liquid Glass in an existing or new app; per-area API reference |
| [`liquid-glass-landmarks-sample.md`](./liquid-glass-landmarks-sample.md) | Sample code walkthrough | Implementing specific effects (background extension, custom badges, toolbar grouping) |

---

## Quick Decision Guide

**"Where do I start?"**  
→ [`liquid-glass-overview.md`](./liquid-glass-overview.md)

**"How do I adopt Liquid Glass in my controls / navigation / toolbar?"**  
→ [`liquid-glass-adoption.md`](./liquid-glass-adoption.md) — find the relevant section

**"How do I implement a background extension effect / custom badge / morphing animation?"**  
→ [`liquid-glass-landmarks-sample.md`](./liquid-glass-landmarks-sample.md)

**"Which APIs do I use for custom glass?"**  
→ `View.glassEffect(_:in:)` (SwiftUI) · `UIGlassEffect` (UIKit) · `NSGlassEffectView` (AppKit)  
→ Wrap multiple elements in `GlassEffectContainer` for performance + morphing

**"My custom backgrounds are breaking the Liquid Glass look"**  
→ [`liquid-glass-adoption.md § Visual Refresh`](./liquid-glass-adoption.md#1-visual-refresh) — remove custom backgrounds from bars/nav/split views

---

## Source Documents

- https://developer.apple.com/tutorials/data/documentation/TechnologyOverviews/liquid-glass.md
- https://developer.apple.com/tutorials/data/documentation/technologyoverviews/adopting-liquid-glass.md
- https://developer.apple.com/tutorials/data/documentation/SwiftUI/Landmarks-Building-an-app-with-Liquid-Glass.md

*Downloaded: 2026-04-07*
