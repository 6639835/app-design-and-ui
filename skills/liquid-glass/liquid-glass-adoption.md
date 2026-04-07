# Skill: Liquid Glass — Adoption Guide

**Source:** https://developer.apple.com/tutorials/data/documentation/technologyoverviews/adopting-liquid-glass.md  
**Applies to:** iOS 26+, iPadOS 26+, macOS 26+, tvOS 26+, watchOS 26+  
**Frameworks:** SwiftUI, UIKit, AppKit

---

## Overview

Adopting Liquid Glass does **not** require reinventing your app. Build with the latest Xcode SDK and review the areas below. Standard system components update automatically; custom components need explicit adoption.

> **Compatibility escape hatch:** Add `UIDesignRequiresCompatibility` key to `Info.plist` to ship with latest SDKs while keeping the old visual appearance.

---

## 1. Visual Refresh

**Goal:** Let the system apply Liquid Glass; remove anything that fights it.

### Rules
- **Remove custom backgrounds** from navigation bars, tab bars, toolbars, split views — let the system determine appearance.
- **Test with accessibility settings:** Reduce Transparency, Reduce Motion — Liquid Glass adapts automatically for system components.
- **Avoid overusing** `glassEffect` — limit to the most important functional elements only.

### APIs to remove custom backgrounds from:

| Framework | APIs |
|---|---|
| SwiftUI | `NavigationStack`, `NavigationSplitView`, `WindowStyle.titleBar`, `toolbar(content:)` |
| UIKit | `UINavigationBar`, `UITabBar`, `UIToolbar`, `UISplitViewController` |
| AppKit | `NSToolbar`, `NSSplitView` |

### Custom Glass APIs (use sparingly):

| Framework | API |
|---|---|
| SwiftUI | `View.glassEffect(_:in:)` |
| UIKit | `UIGlassEffect` |
| AppKit | `NSGlassEffectView` |

---

## 2. App Icons

**Goal:** Multi-layer, dynamic icons that respond to system lighting effects.

### Design Rules
- Provide: **default (light), dark, clear, tinted** appearance variants.
- Use **solid filled, overlapping semi-transparent shapes** — no outline-style designs.
- Let the system apply masking, blurring, shadows — don't bake effects into assets.
- Keep elements **centered** to avoid clipping (system applies rounded rect / circle mask).

### Workflow
1. Design layers in any design tool (Figma, Sketch, etc.)
2. Export layers, import into **Icon Composer** (bundled with latest Xcode; also downloadable from Apple Design Resources)
3. Add background, create layer groupings, adjust opacity
4. Preview with system effects and all appearance variants

### References
- `Xcode/creating-your-app-icon-using-icon-composer`
- Apple Design Resources: https://developer.apple.com/design/resources/

---

## 3. Controls

**Goal:** Controls automatically adopt Liquid Glass; review layout and color.

### Rules
- **Don't hard-code layout metrics** — let system auto-update shapes and sizes.
- **Be judicious with color** — use system colors or define light/dark/increased-contrast variants.
- **Avoid crowding** glass elements — don't layer them on top of each other.
- **Scroll edge effect** — use `scrollEdgeEffectStyle` or `safeAreaBar` / `UIScrollEdgeElementContainerInteraction` for custom bars over scrolling content.
- **Concentric corners** — match rounded shapes to containers.

### New Button Styles (use instead of custom glass):

| Framework | APIs |
|---|---|
| SwiftUI | `.glass`, `.glassProminent`, `.glass(_:)` on `PrimitiveButtonStyle` |
| UIKit | `UIButton.Configuration.glass()`, `.prominentGlass()`, `.clearGlass()`, `.prominentClearGlass()` |
| AppKit | `NSButton.BezelStyle.glass` |

### Concentric Corner APIs:

| Framework | APIs |
|---|---|
| SwiftUI | `Shape.rect(corners:isUniform:)`, `ConcentricRectangle` |
| UIKit | `UIView.cornerConfiguration`, `UICornerConfiguration` |

---

## 4. Navigation

**Goal:** Clear separation between content and navigation layers.

### Rules
- **Establish clear hierarchy** — content layer must be distinct from navigation layer (tab bars, sidebars).
- **Tab bar → Sidebar adaptation** — allow tab bar to adapt to sidebar context.
- **Extend content beneath sidebars/inspectors** using the background extension effect.
- **Tab bar minimize behavior** — optionally recede on scroll.

### Key APIs:

| Feature | SwiftUI | UIKit | AppKit |
|---|---|---|---|
| Tab → Sidebar adapt | `TabViewStyle.sidebarAdaptable` | `UITabBarController.Mode.tabSidebar` | — |
| Split view | `NavigationSplitView` | `UISplitViewController` | `NSSplitViewController` |
| Inspector | `View.inspector(isPresented:content:)` | `UISplitViewController.Column.inspector` | `NSSplitViewItem.init(inspectorWithViewController:)` |
| Background extension | `View.backgroundExtensionEffect()` | `UIBackgroundExtensionView` | `NSBackgroundExtensionView` |
| Tab bar minimize | `.tabBarMinimizeBehavior(.onScrollDown)` | `tabBarMinimizeBehavior = .onScrollDown` | — |

---

## 5. Menus and Toolbars

**Goal:** Organized, icon-assisted menus and grouped toolbar items.

### Rules
- **Use standard selectors** for common actions (Cut/Copy/Paste) — system auto-adds icons.
- **Match top contextual menu actions to swipe actions** for consistency.
- **Group toolbar items** by function — group related actions with a shared background.
- **Use icons over text** in toolbars where possible; always provide accessibility labels.
- **Hide toolbar items (not their content views):**

| Framework | API |
|---|---|
| SwiftUI | `ToolbarContent.hidden(_:)` |
| UIKit | `UIBarButtonItem.isHidden` |
| AppKit | `NSToolbarItem.isHidden` |

### Toolbar Spacer APIs (to separate groups):

| Framework | API |
|---|---|
| SwiftUI | `SpacerSizing.fixed`, `ToolbarSpacer` |
| UIKit | `UIBarButtonItem.fixedSpace(_:)` |
| AppKit | `NSToolbarItem.Identifier.space` |

---

## 6. Windows and Modals

**Goal:** Fluid, arbitrarily resizable windows; properly anchored modals.

### Rules
- **Support arbitrary window sizes** — don't lock to preset sizes.
- **Use split views** for fluid column resizing (automatic transitions).
- **Use layout guides and safe areas** for window controls/title bar placement.
- **Check sheet edges** — content must not crowd rounded corners; check inset half-sheet peeking behavior.
- **Remove custom backgrounds** from popovers — don't add visual effect views to popover content.
- **Specify action sheet source** — always set `sourceView`/`sourceItem` for action sheets.

### Action Sheet / Confirmation Dialog APIs:

| Framework | API |
|---|---|
| SwiftUI | `View.confirmationDialog(_:isPresented:titleVisibility:presenting:actions:)` |
| UIKit | `UIPopoverPresentationController.sourceView` / `.sourceItem` |
| AppKit | `NSAlert.beginSheetModal(for:completionHandler:)` |

---

## 7. Organization and Layout

**Goal:** Lists and forms with updated sizing that lets content breathe.

### Rules
- **Update section header capitalization** to **title-style** (no longer all-caps).
- **Use SwiftUI `Form` with `.grouped` style** to auto-adopt layout metrics.

---

## 8. Search

**Goal:** Platform-consistent search placement and behavior.

### Rules
- **Test keyboard appearance** — search field slides up with keyboard in iOS.
- **Use semantic search tab APIs** — system separates search from other tabs, places at trailing end.

```swift
// SwiftUI
Tab(role: .search) { ... }

// UIKit
UISearchTab { _ in ... }
```

---

## 9. Platform-Specific Considerations

| Platform | Key Action |
|---|---|
| **watchOS** | Adopt standard toolbar APIs and button styles from watchOS 10 |
| **tvOS** | Use standard focus APIs for custom controls; Apple TV 4K 2nd gen+ supports Liquid Glass |

### tvOS Focus APIs:

| Framework | APIs |
|---|---|
| SwiftUI | `View.focusable(_:)`, `EnvironmentValues.isFocused` |
| UIKit | `UIFocusItem`, `UIControl.State.focused` |

---

## 10. Performance

- **Combine custom glass effects** inside a `GlassEffectContainer` for optimal rendering and fluid morphing.
- **Profile your app** after rebuilding — use Xcode Instruments (`Xcode/improving-your-app-s-performance`).

---

## Related Skills

- [`liquid-glass-overview.md`](./liquid-glass-overview.md) — High-level introduction
- [`liquid-glass-landmarks-sample.md`](./liquid-glass-landmarks-sample.md) — Sample code walkthrough
