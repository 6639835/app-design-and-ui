# Skill: Liquid Glass — Landmarks Sample App

**Source:** https://developer.apple.com/tutorials/data/documentation/SwiftUI/Landmarks-Building-an-app-with-Liquid-Glass.md  
**Availability:** iOS 26+, macOS 26+  
**Framework:** SwiftUI  
**Type:** Sample Code Walkthrough

---

## Overview

The **Landmarks** sample app is Apple's reference implementation for Liquid Glass in SwiftUI. It demonstrates a real-world app (explore landmarks worldwide, manage favorites, earn activity badges) built on `NavigationSplitView` with comprehensive Liquid Glass adoption.

---

## Key Concepts Demonstrated

| Concept | Implementation Area |
|---|---|
| Background extension effect | Featured landmark header, landmark detail main image |
| Horizontal scroll under sidebar/inspector | `LandmarkHorizontalListView` inside `LandmarksView` |
| System-provided toolbar glass | `LandmarkDetailView` toolbar items |
| Custom Liquid Glass elements | Activity badges (hexagon shape with `glassEffect`) |
| Liquid Glass morphing animations | `GlassEffectContainer` + `glassEffectID` on badges |
| App icon with Icon Composer | Multi-layer icon with 4 layers |
| Window size adaptation | Split view reflowing |
| Global search | Search conventions across platforms |

---

## Feature Walkthroughs

### 1. Background Extension Effect

**Where:** Featured landmark header (`LandmarksView`) + landmark detail main image (`LandmarkDetailView`)  
**Effect:** Image blurs and stretches under the sidebar/inspector when open → full edge-to-edge experience.

**Implementation pattern:**
```swift
Image(landmark.image)
    .resizable()
    .aspectRatio(contentMode: .fill)
    // Extend to leading and trailing edges of containing view
    .backgroundExtensionEffect()  // ← key modifier
// Add overlay content AFTER the modifier (overlay does NOT extend under sidebar)
.overlay { HeadlineAndButtonView() }
```

**Notes:**
- The sample also extends the image beyond the top safe area and adds interactive extension on scroll-down — these enhance but are **not required** for the background extension effect.
- Reference: `Landmarks-Applying-a-background-extension-effect`

---

### 2. Horizontal Scrolling Under Sidebar/Inspector

**Where:** Continent sections in `LandmarksView` via `LandmarkHorizontalListView`  
**Effect:** Horizontal scroll views extend under the open sidebar or inspector.

**Implementation pattern:**
- Align scroll views to the **leading and trailing edges** of the containing view (not inset from sidebar/inspector columns).

**Reference:** `Landmarks-Extending-horizontal-scrolling-under-a-sidebar-or-inspector`

---

### 3. Toolbar Liquid Glass

**Where:** `LandmarkDetailView`  
**Toolbar items:** Share, Favorite toggle, Collections toggle, Inspector toggle

**Key points:**
- System applies Liquid Glass to toolbar items **automatically** — no custom code needed.
- Items are organized into **related functional groups** (not one flat list).

**Reference:** `Landmarks-Refining-the-system-provided-glass-effect-in-toolbars`

---

### 4. Custom Activity Badges with Liquid Glass

**Where:** Badges view overlaid on landmarks list (iPhone)  
**Trigger:** Person earns a badge by completing all 4 activities for a landmark.

**Implementation pattern:**
```swift
// Badge view structure
Image(systemName: badgeSymbol)           // SF Symbol
Image("hexagon")                          // background shape
    .foregroundStyle(customColor)
    .glassEffect(.regular, in: Hexagon()) // ← apply Liquid Glass to custom shape

// Morphing animations — wrap all related glass elements
GlassEffectContainer {
    ForEach(badges) { badge in
        BadgeView(badge: badge)
            .glassEffectID(badge.id, in: namespace) // ← enables fluid morphing between badges
    }
    ToggleButton()
        .glassEffectID("toggle", in: namespace)
}
```

**Why `GlassEffectContainer`:**
- Optimizes rendering performance for multiple glass elements.
- Enables the system's fluid morphing animation when glass shapes transition into each other.

**Reference:** `Landmarks-Displaying-custom-activity-badges`  
**Deep dive:** `SwiftUI/Applying-Liquid-Glass-to-custom-views`

---

### 5. App Icon with Icon Composer

**Structure:** 4 layers → system produces specular highlights (simulates light reflecting off glass)  
**Variants supported:** Light (default), Dark, Clear, Tinted — user can personalize from Settings.

**Workflow:**
1. Design 4 layers in design tool of choice
2. Import into **Icon Composer** (in Xcode 26 or downloadable from Apple Design Resources)
3. Preview system effects per variant
4. Export for submission

**Reference:** `Xcode/creating-your-app-icon-using-icon-composer`

---

## API Summary

| API | Purpose |
|---|---|
| `View.backgroundExtensionEffect()` | Blur/extend image under sidebar or inspector |
| `View.glassEffect(_:in:)` | Apply Liquid Glass to a custom view/shape |
| `View.glassEffectID(_:in:)` | Tag a glass element for morphing animation identity |
| `GlassEffectContainer { }` | Group glass elements for performance + morphing |
| `NavigationSplitView` | Core split-view navigation structure |
| `View.inspector(isPresented:content:)` | Inspector panel |

---

## App Architecture (Quick Reference)

```
NavigationSplitView
├── Sidebar: landmark list by continent
│   └── LandmarkHorizontalListView (horizontal scroll, extends under sidebar)
├── Detail: LandmarkDetailView
│   ├── Main image (.backgroundExtensionEffect())
│   ├── Toolbar (system glass, grouped items)
│   └── Inspector panel
└── Badges overlay (custom glass + GlassEffectContainer)
```

---

## Related Skills

- [`liquid-glass-overview.md`](./liquid-glass-overview.md) — High-level introduction
- [`liquid-glass-adoption.md`](./liquid-glass-adoption.md) — Per-area adoption checklist and APIs
