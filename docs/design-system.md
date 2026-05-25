# Mudawwin — Design System & Component Library

**iOS 26 · Liquid Glass · Native SwiftUI**
Document 1 of 5 · Part of the Mudawwin documentation set

> **Doc set:** `00-README.md` (index + workflow + glossary) · `01-Design-System.md` *(this file)* · `02-PRD.md` · `03-Infrastructure-and-Agent.md` · `04-Claude-Rules.md`
>
> **Precedence:** the written documents `01`–`04` are the source of truth. Visual mockups are guidance only. A one-off chat prompt never overrides the docs. When a mockup and this document conflict, **this document wins** — Claude Code should stop and ask rather than guess. See `00-README.md`.
>
> **Where this fits the workflow:** used in **Phase 1 Track B** (Claude generates screen mockups from §11) and in **Phase 3** (Claude Code builds each screen referencing its mockup *and* the screen spec in §9).

---

## Purpose of this document

This is the visual and component specification for Mudawwin, a lite-Notion-style personal note + task app for iOS 26. It is detailed enough to:

- Drive UI implementation directly (every token, component, and screen is specified).
- Be pasted into an AI design tool to generate mockups (see the ready-to-use prompt in §11).
- Serve as the source of truth referenced by `.claude/rules/design-system.md` in the Claude Code setup.

---

## 1. Design philosophy

Mudawwin has **two visual layers**, with a hard rule between them.

| Layer | What it contains | Treatment |
|---|---|---|
| **Content layer** (base) | The note canvas, sidebar list, search results | Flat. Content-first. Semantic colors on the system background. **No glass.** |
| **Chrome layer** (above) | Nav/tab bars, sidebar background, toolbars, sheets, slash menu, block-formatting bar, floating "+" | Liquid Glass. Lives inside `GlassEffectContainer` groupings. |

Apple's WWDC25 session 219 ("Meet Liquid Glass") states the rule verbatim: *"You may be tempted to use Liquid Glass everywhere but it is best reserved for the navigation layer that floats above the content of your app."*

Encode this as a project-wide invariant: **glass never touches the editor canvas, and glass never sits on glass** (glass cannot sample glass).

### System accessibility settings — never override them

Use the system Glass APIs so user preferences propagate automatically:

- **Reduce Transparency** (Settings → Accessibility → Display & Text Size) frosts glass into an opaque surface.
- **Increase Contrast** adds borders to glass elements.
- **iOS 26.1** added a system-wide toggle at Settings → Display & Brightness → Liquid Glass: "Clear" (default) vs "Tinted" (more opaque).
- **iOS 26.2** added a per-wallpaper Lock-Screen clock transparency slider.

Mudawwin never hardcodes glass opacity or overrides these — it uses `.glassEffect()` and semantic colors so the system does the work.

---

## 2. Color tokens

All tokens map to **semantic SwiftUI colors**, so light mode, dark mode, Increase Contrast, and Reduce Transparency are handled by the system. **No custom hex colors** — they break Liquid Glass tinting under iOS 26.1's "Tinted" mode and the Reduce Transparency frost.

| Token | Value | Usage |
|---|---|---|
| `canvas` | `Color(.systemBackground)` | Editor and root background |
| `canvasElevated` | `Color(.secondarySystemBackground)` | Sidebar background, sheet content behind glass |
| `surface` | `Color(.tertiarySystemBackground)` | Card-style block containers (rare) |
| `textPrimary` | `Color(.label)` | Body text |
| `textSecondary` | `Color(.secondaryLabel)` | Placeholders, metadata |
| `textTertiary` | `Color(.tertiaryLabel)` | Block-type hints, disabled states |
| `separator` | `Color(.separator)` | Block separators, breadcrumb chevrons |
| `accent` | `Color.accentColor` | Selection, primary actions, focused-block indicator |
| `taskDone` | `Color(.systemGreen)` | Completed checkbox tint |
| `codeBackground` | `Color(.tertiarySystemFill)` | Code-block surface |
| `quoteBar` | `Color(.systemGray3)` | Left accent rule on quote blocks |

The single brand color is the **accent color**, defined once in `Assets.xcassets` with light and dark variants. Everything else is system-semantic.

---

## 3. Typography scale

iOS 26 system fonts. **Dynamic Type is on everywhere** — never hardcode point sizes; never hardcode line heights (TextKit computes them).

| Token | Style | Weight | Use |
|---|---|---|---|
| `largeTitle` | `.largeTitle` | `.bold` | Page title field only |
| `title1` | `.title` | `.semibold` | H1 block |
| `title2` | `.title2` | `.semibold` | H2 block |
| `title3` | `.title3` | `.semibold` | H3 block |
| `body` | `.body` | `.regular` | Paragraph / to-do / list item |
| `bodyEmphasized` | `.body` | `.semibold` | Bold inline text |
| `callout` | `.callout` | `.regular` | Toggle summary line |
| `subheadline` | `.subheadline` | `.regular` | Breadcrumb, sidebar subtitle |
| `footnote` | `.footnote` | `.regular` | Metadata, empty-state subtitle |
| `code` | `.body.monospaced()` | `.regular` | Code block content |

---

## 4. Spacing scale

A strict **4pt grid**.

| Token | Value |
|---|---|
| `xxs` | 2 |
| `xs` | 4 |
| `sm` | 8 |
| `md` | 12 |
| `lg` | 16 |
| `xl` | 24 |
| `xxl` | 32 |
| `xxxl` | 48 |

**Applied rhythm:**

- Between paragraphs: 6pt.
- Before a heading block: 12pt. After a heading: 4pt.
- Sidebar row inset: 16pt leading / 12pt vertical.
- Toolbar item spacing: 8pt, inside `GlassEffectContainer(spacing: 24)`.
- Indent step (lists/to-dos/toggles): 16pt per level, maximum 6 levels.

---

## 5. Corner radii

iOS 26 introduces `ConcentricRectangle` for nested shapes that follow their parent's curvature — use it for any nested shape inside a glass-shaped container (sheets, sidebars).

| Token | Value | Use |
|---|---|---|
| `r-pill` | `Capsule()` | Glass pill buttons, slash-menu rows |
| `r-button` | 14 | Toolbar icon buttons |
| `r-card` | 22 | Modal corners |
| `r-sheet` | 34 | Partial-height sheets (iOS 26 default) |
| `r-block` | 10 | Code block, quote block container |
| `r-input` | 12 | Search field |

---

## 6. Materials, elevation & motion

### One glass elevation only

| Token | Definition | Where |
|---|---|---|
| `Glass.regular` | Standard chrome glass | Toolbar, sidebar background, slash menu |
| `Glass.regular.interactive()` | Tappable glass that bounces on press | Block-formatting bar, floating "+", slash-menu rows |
| `Glass.prominent` | `.buttonStyle(.glassProminent)` (accent-tinted) | Exactly **one** primary action per screen |

`Glass.clear` is reserved for floating controls over imagery — **not used in MVP** (no images yet).

**No shadows on glass.** Lensing already creates depth; manual shadows fight the system rendering.

### Motion principles

1. State transitions: `withAnimation(.snappy)` or `.bouncy(duration: 0.35)`.
2. Morphing glass: use `glassEffectID(_, in: namespace)` so the formatting pill morphs into its color/style submenu, and the slash menu morphs out of the "/" caret position.
3. **Reduce Motion**: `accessibilityReduceMotion` → `.glassEffectTransition(.identity, isEnabled: reduceMotion)` disables morph animations.
4. Editor scroll: `scrollDismissesKeyboard(.interactively)`.
5. Chrome recedes while reading/writing: `tabBarMinimizeBehavior(.onScrollDown)` (iPhone).

---

## 7. Iconography

**SF Symbols 7 only.** Key mappings:

| Concept | Symbol |
|---|---|
| Paragraph | `text.alignleft` |
| To-do (unchecked / checked) | `circle` / `checkmark.circle.fill` |
| Bulleted list | `list.bullet` |
| Numbered list | `list.number` |
| Toggle (collapsed / expanded) | `chevron.right` / `chevron.down` |
| Quote | `text.quote` |
| Code | `chevron.left.forwardslash.chevron.right` |
| Divider | `minus` |
| Page | `doc.text` |
| Folder | `folder` |
| Search | `magnifyingglass` |
| Settings | `gear` |
| Add block | `plus` |
| Drag handle | `line.3.horizontal` |
| Slash menu | `slash.circle` |

**App icon:** designed in **Icon Composer** (Apple's iOS 26 tool) as a layered icon with Default / Dark / Clear / Tinted variants, generated from a 1024×1024 fully opaque, square master. The system applies the rounded mask — no fake bevels, no baked-in rounded corners.

---

## 8. Component library

### A. Block components — content layer, **no glass**

| # | Component | Structure & states |
|---|---|---|
| 1 | `ParagraphBlock` | `UIViewRepresentable<BlockTextView>`. States: empty/placeholder, focused, unfocused. |
| 2 | `HeadingBlock` (H1/H2/H3) | Same text-view wrapper, larger type. Param `level: 1\|2\|3`. |
| 3 | `ToDoBlock` | `HStack { checkbox; BlockTextView }`. Checked state: strikethrough + secondary foreground + green tint. |
| 4 | `BulletedListBlock` | `HStack { Text("•"); BlockTextView }`. Indent inset 16pt/level, max 6. |
| 5 | `NumberedListBlock` | Computed `"\(index)."` ordinal from sibling order at the same indent level. |
| 6 | `ToggleBlock` | Disclosure chevron + summary `BlockTextView` + indented children when expanded. `withAnimation(.snappy)` on toggle. |
| 7 | `DividerBlock` | `Rectangle().fill(.separator).frame(height: 1)`. Non-editable; tapping focuses the next block. |
| 8 | `CodeBlock` | `BlockTextView` in monospaced font on `codeBackground`, `RoundedRectangle(cornerRadius: 10)`. No syntax highlighting in MVP. |
| 9 | `QuoteBlock` | `HStack { Rectangle().fill(.gray).frame(width: 3); BlockTextView }`. |
| 10 | `PageBlock` | Non-editable card: `doc.text` icon + linked-page title. Tapping navigates into the linked page. |

Every block has a left-edge **drag handle** (`line.3.horizontal`) and a leading **`+` affordance** that appear on focus/hover. These live in a hover-only `GlassEffectContainer` so they morph when grabbed.

### B. Editor chrome — **glass**

| # | Component | Spec |
|---|---|---|
| 11 | `SlashCommandMenu` | Floating glass card; filtered command list (H1/H2/H3, To-do, Bulleted, Numbered, Toggle, Quote, Code, Divider, Page). Anchored above the caret via `UITextView.caretRect(for:)`; flips below if near the bottom safe area. Arrow/Return/Escape key handling. `GlassEffectContainer(spacing: 16)`. |
| 12 | `BlockFormattingBar` | The `inputAccessoryView` toolbar. **One shared `UIToolbar` instance** held by an `@MainActor` singleton, assigned as `inputAccessoryView` of every `BlockTextView` — UIKit re-parents it across responders with no keyboard flicker. Buttons: turn-into-type menu, bold, italic, underline, link, indent, outdent, undo, redo, dismiss. |
| 13 | `PageToolbar` | `.toolbar` with back chevron, breadcrumb in `.principal`, ellipsis menu in `.primaryAction`. Adopts Liquid Glass + scroll-edge effect automatically. |
| 14 | `BreadcrumbBar` | `ToolbarItem(placement: .principal)` with a horizontal `ScrollView` of tappable path segments. |
| 15 | `Sidebar` | `NavigationSplitView` sidebar (auto Liquid Glass). `List` + `OutlineGroup` for the folder/page hierarchy. |
| 16 | `PageRow` / `FolderRow` | `Label` with swipe actions (rename / delete / duplicate / move) and drag-to-reorder via `.onMove`. |
| 17 | `SearchField` | `.searchable(text:)` on the sidebar; iOS 26 floating placement. `searchToolbarBehavior(.minimize)`. |
| 18 | `EmptyStateView` | `ContentUnavailableView("No pages", systemImage: "doc.text", description: Text("Tap + to create your first page."))`. |
| 19 | `SettingsRow` | Standard `Form` row. |
| 20 | `FloatingActionButton` | `+` button, `.buttonStyle(.glassProminent)`, `.buttonBorderShape(.circle)`. Sidebar / page-list only. |

---

## 9. MVP screens — look & feel

**Root navigation (v2 adoption — see `/docs/v2-design-adoption.md`):** the app root is a `TabView` with four tabs — **Home**, **Pages**, **Tasks**, **Settings**. Each tab is its own `NavigationStack` so detail views (e.g. PageEditor) survive tab switches. The tab bar uses iOS 26's built-in Liquid Glass treatment automatically.

### Tab 1 — Home

Dashboard. Top: date + time-aware greeting ("Good morning"). Pill-shaped search field that navigates to the Pages tab with focus on its search field. Hero **Continue** card showing the last-edited page (with folder color dot). **Today's tasks** preview: up to three open `.todo` blocks + a `ProgressRing` chip showing completed/total. **Recents** horizontal strip — last five pages. **Folders** 2×2 grid. Exactly **one** glass-prominent button: a "New" `+` in the top-trailing.

### Tab 2 — Pages

`OutlineGroup` over folders + sub-folders + pages + child-pages via `PageNode` (see `Mudawwin/Features/Pages/PageNode.swift`). Top: large title + segmented control **All / Folders / Pinned** (Pinned is a stub until v1.x). `.searchable(text:)` swaps the tree for `SearchView` when the query is non-empty. Pages tab "+" menu creates new pages and folders.

### Tab 3 — Tasks

`ProgressRing` summary header. Segmented control **Open / Today / Completed**. Rows grouped by parent page. Tappable checkbox toggles `Block.isCompleted` via `TaskRepository` (a documented exception to the "all mutations through DocumentStore.execute" rule because the tab edits blocks that aren't necessarily in any open page editor).

### Tab 4 — Settings

`Form` with sections — **Appearance** (System / Light / Dark + a link to the system Liquid Glass setting), **Editor** (default new-block type), **Data** (storage usage; export shown but disabled with "Coming soon"), **Help** (Show app tour — opens the 6-step tour sheet), **About** (version, privacy).

### Page Editor (pushed onto the Pages tab's NavigationStack)

A `ScrollView` containing an **eager `VStack(spacing: 0)`** of block rows. Title row at the top: `TextField("Untitled", ...).font(.largeTitle.weight(.bold))`. Below the title: `PageEditorMeta` — page-icon badge + folder color dot + word count + read time + task progress chip + last-edited time.

Tab/Return moves focus into the first block. Each block row reveals its drag handle and `+` affordance on focus/hover. Tapping `+` opens the slash menu. Tappable empty space below the last block creates a new paragraph block. H2 blocks that follow a non-heading block carry a hairline divider above them.

*Chrome:* back chevron (auto), breadcrumb in `.principal`, ellipsis menu in `.primaryAction`. Keyboard accessory: the shared `BlockFormattingBar` (grouped clusters with subtle dividers). `scrollDismissesKeyboard(.interactively)`, `scrollEdgeEffectStyle(.soft, for: .top)`.

### Search

Triggered by `.searchable` on the Pages tab. Replaces the OutlineGroup with grouped sections (Pages, Block matches). Each result row: page title + a 2-line snippet with the matched term highlighted in `accentColor`.

### Onboarding / Empty State

**First-launch:** single screen — headline, three feature bullets, one glass-prominent "Create your first page" button. Shown in the Pages tab when no folders + no pages exist.

**Multi-step app tour (Settings entry only):** behind a "Show app tour" button in Settings → Help, a sheet plays the six-step tour — Welcome / Blocks / Slash / Private / Appearance / Ready. Independent of first-launch state; can be replayed any time.

### Sheets & modals

- **App tour:** `.sheet`, 6-step TabView with page indicator.
- **Settings:** sectioned `Form` (presented as a tab, not a sheet, in v2).
- **Move-to-folder:** `.presentationDetents([.medium, .large])` with a folder tree.
- **Rename:** `.alert` with a `TextField`.
- **Delete:** `.confirmationDialog`.
- **Page menu:** `Menu` from the toolbar ellipsis.

---

## 10. Accessibility requirements (design-level)

- **VoiceOver:** every block exposes a meaningful label + trait; the drag handle exposes a custom action "Move block."
- **Dynamic Type:** full range XS–AX5; blocks reflow, never truncate.
- **Reduce Transparency:** system frosts glass automatically; provide an opaque fallback for any *custom* glass surface.
- **Reduce Motion:** disable `glassEffectTransition` morphs.
- **Contrast:** all text ≥ 4.5:1 against its background.

---

## 11. Paste-into-Claude design prompt

> Generate iOS 26 Liquid Glass mockups for **[SCREEN NAME]**. Adopt these rules strictly:
>
> - Two visual layers: flat content; Liquid Glass chrome on top only.
> - Glass appears only on: tab bars, sidebars, toolbars, sheets, floating buttons, slash menu, block-formatting bar.
> - The editor canvas, lists, and search results are **FLAT** — no glass.
> - Colors: `Color(.systemBackground)`, `.secondarySystemBackground`, `.label`, `.secondaryLabel`, `.tertiaryLabel`, `.separator`, `.accentColor`. No custom hex.
> - SF Symbols 7 only.
> - Corner radii: pill, 14, 22, 34, 10, 12.
> - No custom shadows on glass; never glass on glass.
> - Respect Dynamic Type; show the Reduce Transparency and Reduce Motion fallback states next to the default.
> - Use `GlassEffectContainer` for clusters; `.buttonStyle(.glassProminent)` on exactly one primary action per screen.
>
> Output: annotated mockups in **light**, **dark**, **iOS 26.1 Tinted mode**, and **Reduce Transparency mode**.

---

*End of Document 1 — Design System. See `00-README.md` for the workflow, `02-PRD.md` for product requirements, `03-Infrastructure-and-Agent.md` for the technical foundation and Claude Code setup, and `04-Claude-Rules.md` for the `.claude/rules/` files.*
