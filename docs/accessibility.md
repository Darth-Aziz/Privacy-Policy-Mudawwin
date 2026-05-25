# Mudawwin — Accessibility Nutrition Label

Claims to submit in App Store Connect under **App Information → Accessibility**.

These claims correspond to iOS 26's Accessibility Nutrition Labels feature. The label is shown on the app's App Store page so users with accessibility needs can see what we support before downloading.

## Supported features

### ✅ VoiceOver
Every interactive element is labeled. Every editor block announces its type and content. Headings carry the `.isHeader` trait so VoiceOver navigates by heading. Page-link blocks carry the `.isLink` trait. Verified manually via the iOS Accessibility Inspector.

### ✅ Dynamic Type
All text uses system text styles via the `Typography` enum and `UIFont.preferredFont(forTextStyle:)`. Editor blocks reflow vertically at every Content Size Category through AX5 — no truncation. Verified by setting AX5 in Settings → Accessibility → Display & Text Size → Larger Text.

### ✅ Sufficient Contrast (4.5:1+)
All text uses semantic system colors (`.label`, `.secondaryLabel`, `.tertiaryLabel`) on the `systemBackground` family. The accent color (`AccentColor.colorset`) is tuned for both light and dark mode contrast. Verified with the iOS Accessibility Inspector contrast checker.

### ✅ Reduce Motion
The two app-defined animations — toggle-chevron rotation and slash-menu overlay — are wrapped in `mudReduceMotionAware(_:value:)`, which disables the animation when `\.accessibilityReduceMotion == true`. System Liquid Glass transitions inherit Reduce Motion automatically.

### ✅ Reduce Transparency
All Liquid Glass surfaces (formatting bar, slash menu, sidebar header button, FAB, settings sheet) go through Apple's system `.glassEffect()` family of APIs. Reduce Transparency frosts them to opaque surfaces automatically.

## Not supported (yet)

- **Voice Control** — should work via the system because all our interactive elements have labels. We don't claim it explicitly until tested.
- **Switch Control** — same as Voice Control. Works in principle, not explicitly verified.
- **Captions / Audio Descriptions** — N/A; Mudawwin has no media.
- **Sign Language** — N/A.
- **Haptic feedback for VoiceOver** — uses system defaults; no custom haptics added.

## Submission notes

In App Store Connect:
1. App Information → Accessibility → Add Accessibility Nutrition Label.
2. Check the four supported features above.
3. Save & submit alongside the build.

Reference: [Apple — Accessibility Nutrition Labels for App Store Connect](https://developer.apple.com/documentation/appstoreconnectapi).
