# Mudawwin — Product Requirements Document

**iOS 26 · Native · Local-first · Single-user**
Document 2 of 5 · Part of the Mudawwin documentation set

> **Doc set:** `00-README.md` (index + workflow + glossary) · `01-Design-System.md` · `02-PRD.md` *(this file)* · `03-Infrastructure-and-Agent.md` · `04-Claude-Rules.md`
>
> **Precedence:** the written documents `01`–`04` are the source of truth. Visual mockups are guidance only. A one-off chat prompt never overrides the docs. See `00-README.md`.
>
> **Where this fits the workflow:** the PRD is referenced throughout — it defines *what* to build. Document 1 defines *how it looks*; Document 3 defines *how it's built*. Feed all docs to Claude Code via the repo, not just this one.

---

## 1. Product vision

A personal, native iOS note + task app that brings Notion's block flexibility to a fast, private, offline-first iPhone experience — without bloat, sync friction, databases, or collaboration.

Mudawwin is local-first, single-user, and supports deep nesting. It captures a thought in under two seconds and lets the user express structure entirely from the keyboard.

---

## 2. Goals

1. Capture a thought in **under 2 seconds** from a cold launch.
2. Express structure **entirely from the keyboard**, via slash commands and Markdown shortcuts.
3. Feel genuinely **native on iOS 26** — Liquid Glass, Dynamic Type, VoiceOver, system gestures.
4. Be **fully usable offline**. Zero network in the MVP.
5. Be **architected to accept** CloudKit sync, iPad/Mac layouts, and export later — without rewrites.

---

## 3. Non-goals (MVP)

- No iCloud / CloudKit sync; no account.
- No iPad-specific layout, Mac Catalyst, widgets, Shortcuts, or Share extension.
- No collaboration, sharing, comments, or mentions.
- No databases, tables, kanban, or calendar views.
- No file attachments, images, or audio.
- No web clipper; no Notion / Markdown / Apple Notes import.
- No Arabic UI / full RTL chrome and no localized app name in v1.0 — the chrome is English/LTR. (Arabic *content* in the editor is supported; see §10.)
- No AI features.
- No export in v1.0 (Markdown export is planned for v1.1).

---

## 4. Target user

A single-user **personal-knowledge keeper**. They want Apple-Notes simplicity with Notion's block flexibility on iPhone — for journaling, planning, drafting, and nested project notes. They are not a team user and do not need collaboration.

---

## 5. Personas

### Pia — primary

33, product manager. Uses Apple Notes for groceries and Notion for personal organization, but finds Notion slow and heavy on iPhone. Wants the block model to feel fast and native. Captures quick thoughts constantly throughout the day.

### Sam — secondary

28, novelist. Uses nested pages for character bios and chapter outlines. Cares deeply about typography, keyboard ergonomics, and Dynamic Type. Writes long-form, structured content in deep hierarchies.

---

## 6. Key user journeys

1. **Cold capture** — Open → tap "+" → land on an untitled page with the title focused → type → swipe down to dismiss. Under 2 seconds to first character.
2. **Build a structured note** — `/h1` → heading; `/todo` → task; Tab → indent; `/page` → nested page.
3. **Browse and find** — Pages tab → folder → page → editor.
4. **Search** — Pull down on the Pages tab → type → tap a result → land directly at the matching block.
5. **Reorganize** — Long-press a Pages-tab page → drag into a folder. In the editor, long-press a block's drag handle → reorder; Tab / Shift-Tab to indent / outdent.
6. **Glance dashboard** — Open → land on Home → see today's date, last-edited page (Continue card), today's tasks, recent pages, folders grid.
7. **Triage tasks** — Tap Tasks tab → see all open to-dos grouped by page → check off without opening a page.

---

## 7. Feature list by epic

### Epic A — Block editor

- **A1** Per-block editing — each block is its own editable view.
- **A2** Block types: Paragraph, H1, H2, H3, To-do, Bulleted, Numbered, Toggle, Quote, Code, Divider, Page (link).
- **A3** Slash menu — triggered by `/` at the start of an empty block.
- **A4** Markdown shortcuts — `#`, `##`, `###`, `-`, `*`, `1.`, `[]`, `>`, ` ``` ` auto-convert on space.
- **A5** Block operations — split on Return, merge on Backspace-at-start, Tab/Shift-Tab indent, drag-reorder, delete, convert type.
- **A6** Inline formatting — bold, italic, underline, strikethrough, inline code, link.
- **A7** Undo / redo — command stack.
- **A8** Input-accessory bar — turn-into menu, formatting, indent/outdent, undo/redo, dismiss.
- **A9** Per-block `+` affordance and drag handle on focus/hover.

### Epic B — Pages and folders

- **B1** Create / rename / delete / duplicate a page.
- **B2** Create / rename / delete a folder.
- **B3** Drag-reorder in the sidebar.
- **B4** Arbitrary nesting — page-in-page and folder-in-folder.
- **B5** Breadcrumb in the page toolbar.
- **B6** Page title separate from the first block.

### Epic C — Navigation (v2 — TabView root)

- **C1** `TabView` root with four tabs: Home, Pages, Tasks, Settings. iOS 26 floating Liquid Glass tab bar.
- **C2** Home tab: date + greeting, hero Continue card (last-edited page), Today's tasks preview, Recents strip, Folders grid. One glass-prominent "+" action.
- **C3** Pages tab: `OutlineGroup` over folders + sub-folders + pages + child-pages; segmented control All / Folders / Pinned (Pinned stubbed for v1.x).
- **C4** Tasks tab: aggregates `.todo` blocks across all pages; Open / Today / Completed segments; ProgressRing summary.
- **C5** Recently opened (top 5) — Home tab.
- **C6** Liquid Glass tab bar; flat content layer in every tab.
- **C7** Each tab is its own `NavigationStack` — push detail (PageEditor) survives tab switches.

### Epic D — Search

- **D1** Full-text search over page titles and block plain-text content.
- **D2** Search-as-you-type, 150ms debounce.
- **D3** Grouped results — Pages / Block matches.
- **D4** Result tap navigates to the block and scrolls it into view.

### Epic E — Settings

- **E1** Appearance — System / Light / Dark.
- **E2** Default new-block type.
- **E3** Always-show-drag-handles toggle.
- **E4** Storage usage display.
- **E5** About / version / privacy.
- **E6** "Show app tour" — replays the 6-step onboarding tour as a sheet (Welcome / Blocks / Slash / Private / Appearance / Ready).

### Epic F — Foundations

- **F1** SwiftData persistence — CloudKit-ready schema, local in the MVP.
- **F2** Autosave with 250ms debounce.
- **F3** `VersionedSchema` + `SchemaMigrationPlan` from day 1.
- **F4** Dynamic Type, VoiceOver, Reduce Transparency, Reduce Motion.
- **F5** First-launch onboarding.

---

## 8. Detailed functional requirements — block editor

### Creation

- **F-A1.1** Return at the end of a non-empty block → a new Paragraph below; focus moves to it.
- **F-A1.2** Return mid-text → split: the suffix becomes a new block of the same type immediately below; caret at offset 0 of the new block.
- **F-A1.3** Return on an empty list/to-do block → convert it to a Paragraph (Notion-style list escape).
- **F-A1.4** Tap the leading `+` → the slash menu opens, anchored to that row.

### Deletion / merge

- **F-A2.1** Backspace at offset 0 → merge the current text into the end of the previous block; caret lands at the merge point.
- **F-A2.2** If the previous block is non-editable (divider) or a Page block → the first Backspace focuses it; the second deletes it.
- **F-A2.3** An empty list/to-do + Backspace → convert to Paragraph (same as F-A1.3).
- **F-A2.4** The block menu has an explicit Delete action.

### Indent / outdent

- **F-A3.1** Tab at block start on a list-family block → indent one level (max 6). Shift-Tab outdents.
- **F-A3.2** Tab on a non-list block → inserts a tab character.
- **F-A3.3** Numbered-list ordinals recompute on indent/outdent.

### Drag-to-reorder

- **F-A4.1** Long-press the drag handle → the block lifts with an interactive glass effect and tracks the finger.
- **F-A4.2** Drop targets render as a 2pt accent-tinted insertion line.
- **F-A4.3** The new `order` (fractional-index string) persists immediately.

### Convert type

- **F-A5.1** The block-type menu changes the type without losing text.
- **F-A5.2** `/turn` lists the same set of types.
- **F-A5.3** Markdown shortcuts trigger on space at offset 0 of an empty/Paragraph block.

### Slash menu

- **F-A6.1** `/` at the start of an empty block opens the menu.
- **F-A6.2** It fuzzy-filters as the user types.
- **F-A6.3** Arrow keys navigate; Return commits; Escape closes (caret stays at the `/`).
- **F-A6.4** Tapping outside the keyboard also commits the highlighted item.

### Inline formatting

- **F-A7.1** Selecting text → a formatting bar appears above the selection with B / I / U / S / inline-code / link.
- **F-A7.2** Toggles set or clear `InlineRun.styles` on the selected range.
- **F-A7.3** The link action prompts via an `.alert` for URL + display text.
- **F-A7.4** Cmd-B / Cmd-I / Cmd-U work via system `UIKeyCommand` (free with hardware keyboards).

### Undo / redo

- **F-A8.1** The command stack is page-scoped.
- **F-A8.2** Shake and Cmd-Z trigger Undo; Cmd-Shift-Z triggers Redo.
- **F-A8.3** Block create / delete / type-change / reorder / indent / text-edit all push commands.
- **F-A8.4** Stack depth is 200; the oldest command is dropped on overflow.

---

## 9. User stories with acceptance criteria

### US-1 — Create a new page

*As Pia, I want to create a new page instantly.*
**Given** I'm on the sidebar, **when** I tap "+", **then** a new untitled page is created in the current folder, opens in the editor with the title focused, and the keyboard appears within 250ms.

### US-2 — Type a heading via slash command

*As Pia, I want to make a heading without leaving the keyboard.*
**Given** I'm focused on an empty block, **when** I type `/`, **then** the slash menu appears within 100ms anchored above the caret. **When** I type `h1`, "Heading 1" is the first result; **and** pressing Return converts the block to H1 with the `/h1` text removed.

### US-3 — Split a paragraph by Return

*As Sam, I want Return to split text where my cursor is.*
**Given** a paragraph "Hello world" with the caret after "Hello ", **when** I press Return, **then** the current block contains "Hello ", a new paragraph below contains "world", and the caret is at offset 0 of the new block.

### US-4 — Merge with Backspace at start

*As Sam, I want Backspace at the start of a block to merge it upward.*
**Given** the caret is at offset 0 of block N (text "world"), **when** I press Backspace, **then** block N-1's text gains "world" appended, block N is deleted, and the caret lands between the original block N-1 text and "world".

### US-5 — Toggle a to-do

*As Pia, I want to check off tasks.*
**Given** a to-do block, **when** I tap the checkbox, **then** strikethrough is applied and `isCompleted` becomes true. **When** I tap again, both revert.

### US-6 — Drag-to-reorder blocks

*As Pia, I want to rearrange my blocks.*
**Given** five blocks, **when** I long-press block 3's handle and drag it above block 1 and release, **then** the document order becomes [3, 1, 2, 4, 5] and the persisted `order` strings reflect it.

### US-7 — Nest pages

*As Sam, I want pages inside pages.*
**Given** I'm in "Chapter 1", **when** I type `/page`, press Return, and enter a name, **then** a new sub-page exists as a child of "Chapter 1", appears nested under it in the sidebar, and tapping the page block opens it.

### US-8 — Search and jump

*As Pia, I want to find a note fast.*
**Given** a page containing "Mom's birthday", **when** I search "birthd", **then** the page appears in results within 200ms with the snippet highlighted, **and** tapping it navigates to the page and scrolls the matching block into view with a brief highlight.

### US-9 — Survive a crash

*As any user, I don't want to lose work.*
**Given** I've typed for 30 seconds, **when** the app is killed, **then** on relaunch all text up to within 500ms of the kill is present.

---

## 10. Non-functional requirements

### Performance

- Cold launch → interactive page list: **≤ 700ms** on iPhone 12 and newer.
- Opening a 200-block page: **≤ 250ms**.
- Typing latency: **≤ 16ms per keystroke** up to 300 blocks.
- Memory: **< 120MB** resident with a 500-block document open.

### Accessibility

- Full VoiceOver — every block has a meaningful label and trait; the drag handle exposes a custom "Move block" action.
- Full Dynamic Type — XS through AX5; blocks reflow.
- Reduce Transparency — handled by the system; opaque fallback for any custom glass surface.
- Reduce Motion — disables `glassEffectTransition`.
- Color contrast ≥ 4.5:1.

### Offline

- 100% offline. Zero network code in the MVP.

### Localization & Arabic-friendly content

- The UI **chrome** (toolbars, sidebar, settings labels, onboarding) is **English / LTR** for the MVP.
- The **editor** must correctly render and edit **Arabic and other RTL content**: `BlockTextView` respects the natural writing direction of the text it contains, so an Arabic paragraph reads right-to-left while the chrome stays LTR. Mixed LTR/RTL within a block is handled by the system bidi algorithm — do not force a base direction.
- Block layout (checkbox side, bullet side, drag handle) stays LTR-anchored in the MVP; per-block direction mirroring is part of the deferred full-RTL pass.
- Full RTL chrome localization, an Arabic UI, and a localized Arabic display name (مُدوّن) are deferred — see §3 and §11.

### Data integrity

- 250ms debounced autosave + an immediate flush on `scenePhase` → `.background`.
- Atomic writes — no partial-page state on disk.
- Schema versioned via `VersionedSchema` from v1.0.0.

### Privacy

- Zero data leaves the device. App Privacy label: "Data Not Collected." No analytics SDKs.

---

## 11. Phased roadmap — out-of-scope items

| Phase | Theme | Items |
|---|---|---|
| **v1.0 (MVP)** | This document | Block editor, pages, folders, search, settings — iOS, local |
| **v1.1** | Polish + export | Markdown export, Favorites/pinned, recent searches, iPad keyboard shortcuts |
| **v1.2** | Sync | CloudKit via SwiftData (schema is already CloudKit-ready) |
| **v1.3** | iPad + Mac | Adaptive layout, Mac Catalyst |
| **v1.4** | Power features | Widgets, Share extension, Shortcuts, Lock-Screen quick capture |
| **v1.5** | Localization | Full RTL chrome, Arabic UI, localized app name (مُدوّن), per-block direction mirroring |
| **v2.0** | Rich content | Images, file attachments, callouts |

**Deferred indefinitely:** databases/tables, collaboration, real-time multi-user editing.

---

## 12. Success metrics

Measured via App Store Connect only — there is **no in-app analytics**.

- DAU/MAU ≥ 50%.
- 7-day retention ≥ 35%.
- Median pages per active user ≥ 5 after 14 days.
- Median session length ≥ 90 seconds.
- App Store rating ≥ 4.5 after 100 reviews.
- Crash-free sessions ≥ 99.5%.

---

*End of Document 2 — PRD. See `00-README.md` for the workflow, `01-Design-System.md` for the design system, `03-Infrastructure-and-Agent.md` for the technical foundation and Claude Code setup, and `04-Claude-Rules.md` for the `.claude/rules/` files.*
