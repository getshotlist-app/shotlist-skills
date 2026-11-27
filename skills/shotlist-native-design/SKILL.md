---
name: shotlist-native-design
description: Use when building, restyling or reviewing SwiftUI screens for iOS, iPadOS or macOS (paywalls, onboarding, settings, lists, detail views, Mac windows and toolbars), or when a SwiftUI UI looks generic, AI-made, amateurish or "not native". Works with or without the Shotlist MCP.
license: MIT
metadata:
  author: Shotlist (shotlist.design)
  version: 0.1.0
---

# Native SwiftUI design

Users compare your screen with the best apps on their phone or Mac within
seconds. Generic AI UI is recognisable: invented decoration on top of
custom-built controls. Native UI is the opposite: system components,
system type and colour, and decoration only where a real app proves it works.

**Core principle:** every visual decision comes from one of three sources:
the platform (system controls, text styles, semantic colours), a reference
screen you can name, or the user's brand. Anything else is invented, and
invented decoration is what makes a screen look AI-made.

## 1. References before code

| Situation | Do this |
|---|---|
| Shotlist MCP connected | Follow **shotlist-research**: 3 primary references and a written spec before code. |
| No MCP, user can share | Ask once for 2–3 screenshots or apps they admire for this screen. |
| No references, user not reachable | Platform conventions plus the brand and the product's own content (section 5). Say that no references were used. |

## 2. Typography

- Use text styles: `.largeTitle`, `.title`…`.headline`, `.body`,
  `.subheadline`, `.footnote`, `.caption`. They scale with Dynamic Type.
  `.font(.system(size: 17))` does not. Write it only for a fixed-size
  element like a glyph inside a fixed frame.
- Custom fonts only with `relativeTo:`:
  `.font(.custom("Brand-Bold", size: 34, relativeTo: .largeTitle))`.
- One display size per screen. Hierarchy comes from size and weight steps
  of the ramp, not from colour or uppercase.
- Prices, counts, timers: `.monospacedDigit()`. Format with
  `Text(price, format: .currency(code: "USD"))` or StoreKit's
  `displayPrice`, never string concatenation.

## 3. Colour

- Semantic first. Light and dark mode then work on day one.
  - Both platforms: `.primary`, `.secondary`, `.tertiary`, `.tint`,
    `.background`, `.separator`.
  - iOS: `Color(.systemBackground)`, `Color(.secondarySystemBackground)`.
  - macOS: `Color(nsColor: .windowBackgroundColor)`, `.controlBackgroundColor`,
    `.textBackgroundColor`.
- Brand colours live in the asset catalog with a dark variant and are used
  by name. `Color(red:green:blue:)` inside a view is a finding.
- One accent per screen, set with `.tint`. Text on a coloured fill must
  pass contrast in both modes.

## 4. Native controls, not rebuilt ones

| Need | Use |
|---|---|
| Settings, forms, grouped rows | iOS: `Form` / `List` with `.insetGrouped`. macOS: `Form` with `.formStyle(.grouped)` inside the `Settings` scene. Sections with headers and footers on both |
| On/off | `Toggle` (tinted), never a custom capsule |
| Choice | `Picker` (segmented, menu, inline), `Menu` |
| Icons | `Label` + SF Symbols. Never icons drawn with `Path` |
| Drill-in | `NavigationLink` in a `NavigationStack` with `.navigationTitle` |
| Short task / options | `.sheet` with `.presentationDetents` |
| Empty state | `ContentUnavailableView` |
| Row actions | `.swipeActions`, `.contextMenu` |
| Share, photos | `ShareLink`, `PhotosPicker` |
| Subscription purchase | `SubscriptionStoreView` as the baseline, custom only with a reason |

Rounded shapes: `RoundedRectangle(cornerRadius: r, style: .continuous)`.
On iOS 26, `.glassEffect()` belongs to controls floating over content
(toolbars, floating buttons), not to every card.

## 5. Decoration needs a source

These are the typical tells of AI-built screens. Each one is allowed **only
when a named reference or the brand does it**; then match the reference's
proportions instead of exaggerating them.

| Invented look | Native default |
|---|---|
| Full-screen dark gradient with blurred glow circles behind everything | System background, or the one image or colour field the reference uses |
| Glowing orb or abstract shape as the hero | Real product content: a screenshot, a session, the user's data |
| Every benefit in a tinted icon tile | Plain `Label` rows or a short list; tiles only if a reference has them |
| Uppercase, letter-spaced "SAVE 50%" capsule | Plain text: "$59.99/year · $5.00/month" |
| Serif headline as shorthand for "premium" | The app's own type ramp |
| `repeatForever` ambient animation | Still, or one entrance transition |
| Hard-coded RGB everywhere | Semantic colours plus named brand colours |
| Invented names, stats or testimonials | Real copy from the user, or clearly marked placeholders |
| Uppercase "BEST VALUE" capsule | Selected-state tint on the plan, plus a sentence-case "Best value" in `.caption.weight(.semibold)` |

**Plain is a failure too.** A screen made only of system controls, with
no visual anchor, reads as a template. Give every primary screen (paywall,
onboarding step, empty state, home) **one visual anchor** from an allowed
source:

- **The product itself:** a real screenshot, a session cover, the user's own
  data as a chart, artwork from the asset catalog.
- **The brand:** the app icon at large size, the brand colour as a full
  field (a named asset colour), the brand's illustration style.
- **A reference you can name:** match its proportions.

A gradient that makes text legible over the anchor image is part of using
that image, not decoration. Fade from the image into the background colour
inside the image's area only.

If the artwork doesn't exist yet, place a named asset
(`Image("PaywallHero")`) at the size the design needs and list it as a TODO.
Don't draw a stand-in orb or blob in code.

## 6. Paywalls

- Show price, billing period and what renews. Put trial terms next to the
  CTA ("7 days free, then $59.99/year"), not in a footnote.
- Include Restore Purchases plus Terms and Privacy links, and keep the
  close button visible. App Review checks all of these.
- The CTA label states the action: "Start Free Trial", not "Continue".
- Read prices from StoreKit (`product.displayPrice`), not literals. Add a
  StoreKit configuration file (`.storekit`) so previews and the simulator
  load real-looking products.
- Structure that converts: the visual anchor, at most 3 benefits, the plan
  picker with yearly preselected and its per-month equivalent, then the CTA
  with trial terms. Add social proof only when the user supplies real numbers.
- Choosing the implementation:
  - `SubscriptionStoreView` with your hero as its marketing content: use it
    when a standard plan list is fine. It draws the plans, Restore and the
    legal links for you.
  - Custom plan cards built from StoreKit `Product`s: use them when the
    references or the brief need a per-month price, a "Best value" label or
    a specific CTA wording. Say which of these it was.

## 7. Motion and feedback

- System springs (`.smooth`, `.snappy`, `.bouncy`) and system transitions.
  One entrance per screen at most.
- `.sensoryFeedback(.selection, trigger:)` when a choice changes.
  `.success`/`.error` for outcomes. No haptics on scroll.
- Honour `@Environment(\.accessibilityReduceMotion)`.

## 8. macOS is not a big iPhone

- Use `NavigationSplitView` with a sidebar `List`, `.toolbar` items and
  `.searchable(placement: .toolbar)`.
- Every action also lives in the menu bar: `.commands { CommandGroup … }`
  with `.keyboardShortcut`. Add a `Settings { }` scene for preferences.
- Rows get `.contextMenu`, and lists support the Delete key via
  `.onDeleteCommand`. Use `.help("…")` tooltips on toolbar buttons.
- Keep Mac density: `.body` is 13 pt on macOS, so don't enlarge it. No
  full-width iOS buttons, and use `.controlSize` for compact controls.
- The window needs a sensible `.frame(minWidth:minHeight:)` and has to
  hold up when resized.
- On macOS 26 the system draws the sidebar and toolbar in Liquid Glass, so
  don't paint backgrounds behind them. Group related toolbar buttons with
  `ToolbarItemGroup` and separate the groups with `ToolbarSpacer`.
- Check before reporting:
  - every toolbar action also exists as a menu command
  - Delete, ⌘N and ⌘F work
  - nothing uses iOS sizes
  - the window has been seen at its minimum size and at a wide size

## 9. Done means checked

1. Build and run it, in the simulator for iOS and as an app or preview for
   macOS.
2. Take screenshots:
   - iOS: light mode, dark mode, and the largest accessibility text size.
   - macOS: light mode, dark mode, the window at its minimum size, and the
     window at a wide size. Capture it with `screencapture -x -l <windowID>`
     or a screen-region capture.
3. Put the screenshots next to the references and fix the largest
   difference. Repeat until you cannot name one.
4. Before reporting, grep your diff for `.system(size:`, `Color(red:`,
   `Path {` icons and `repeatForever`. Each hit needs a reason.
5. If you cannot build or run, say so plainly and list what is unverified.
   The grep in step 4 still applies.

| Rationalisation | Reality |
|---|---|
| "The gradient makes it feel premium" | Premium apps get there with content and type. Name the reference or drop it. |
| "Fixed sizes keep the layout exact" | They break Dynamic Type and accessibility review. Use text styles and let layout adapt. |
| "A custom toggle matches the brand" | `.tint` matches the brand. A rebuilt control feels fake at once. |
| "No time for screenshots" | The screenshot comparison is the step that measurably improves quality. |
