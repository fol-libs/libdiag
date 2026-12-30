# Layout Engine & Rendering

## Unified Layout IR (`src/layout.fol`)

`build_layout(diag, cache, cfg)` is a pure `fun[exp]` that lowers a `Diagnostic` and `SourceCache` into a `LayoutDoc` — a sequence of `LayoutRow`s, each containing `StyledSeg`s tagged with a semantic `StyleRole`, optional `libcolr::Color` override, and optional OSC 8 `link_url`.

Both renderers in `src/render.fol` consume this exact `LayoutDoc`:

- `render_plain` (`fun[exp]`): concatenates `seg.text` verbatim.
- `render_styled` (`pro[exp]`): paints each segment via `libcolr::paint(seg.text).with_style(st)` (plus `.link(seg.link_url)` when present) and `.render_with(pol)`.

## Renderer Styles & CharSets

`RenderConfig` supports three `RendererStyle` modes and three `CharSet` glyph tables:

| `RendererStyle` | Output Shape |
|---|---|
| `Rich` | Header (`error[E0308]: msg`) followed by bordered source box(es), Fix-It diffs, notes, helps, docs link, and related diagnostics. |
| `TransportFirst` | Exact single-line transport headline on line 1 (matching `render_transport`), with the source box opening directly beneath without repeating the headline. |
| `Compact` | Single-line POSIX/GCC/quickfix transport string (`file:line:col: severity[code]: msg`). |

`CharSet::Unicode` uses rounded box-drawing glyphs (`╭─[`, `│`, `──┬──`, `╰──`, `───╯`, `▲`, `·`). `CharSet::Ascii` uses pure 7-bit ASCII (`/-[`, `|`, `^`, `` ` ``, `---'`, `:`). `CharSet::Compact` uses minimal ASCII (`+-[`, `|`, `+`).

## Core Layout Algorithms

### Multi-File Grouping & Gutter Alignment

Valid `file_id`s from `diag.labels` are ordered deterministically with the primary label's file first (`╭─[ file:line:col ]`) and subsequent labeled files joined via `├─[ other:line:col ]`. Files touched only by Fix-Its never produce empty `╭─[ file:1:1 ]` boxes; instead, the footer renders `in <file.name>:` headers before each file's diff lines. Gutter width (`gutter_width_for_line`) is computed once across every visible source line **and** every Fix-It diff line so the vertical `│` bar stays aligned even when a Fix-It touches a 3-digit line number far from the primary label.

### Context Windows & Gap Collapsing

Each label anchor expands by `context_before` and `context_after`. Adjacent windows separated by `<= gap_collapse_lines` (default `3`) merge automatically; larger gaps emit a skip row (`·` / `:`) carrying active multi-line tracks through the gap with zero trailing whitespace.

### Multi-Line Track Allocator & Crossings

Labels with `start_line < end_line` are sorted by `(line_height asc, start_line asc, start_col asc)` and greedily assigned to the lowest non-overlapping track. Inner/shorter spans receive the innermost tracks closest to the source text, while outer spans wrap cleanly around them:

- **Crossings:** Horizontal start and end arms emit `g.xbar` (`┼` in Unicode, `+` in Ascii/Compact) whenever they cross an active vertical track (such as interleaved spans `1..4` and `2..5`).
- **Mid-line starts (`start_col > 0`) & same-line starts:** Multi-line spans starting at `start_col > 0` (or secondary spans starting on the same line) draw an aligned top-pointer row (`╭───╮` / `/---\`) directly above the opening character.
- **Half-open newline ends:** A half-open span ending at column 0 right after `\n` adjusts cleanly to the end of the preceding line without drawing a phantom line.

### Single-Line, Overlapping & Multi-Line Messages

Inline labels on a line are sorted by `(start_col asc, end_col desc, priority desc, order asc)` and greedily interval-colored into non-overlapping tiers:

- **Non-overlapping (single tier):** Renders one underline row with midpoint anchors (`┬`) and drops label messages right-to-left so vertical stems (`│`) never cross.
- **Overlapping (multi-tier):** Renders each disjoint tier's underline bar directly above its right-to-left connectors, cycling distinct truecolor accents from `theme.accent_cycle` so overlapping spans remain immediately distinguishable.
- **Zero-width / EOF spans:** Render a single-column upward caret (`▲` / `^`) at the exact display column.
- **Multi-line messages & metadata sanitization:** Multi-line `label.message` and multi-line ending messages split on `\n` with aligned continuation rows carrying active stems and tracks. All text fields (`diag.message`, `code`, `Severity::Custom`, `label.message`, `notes`, `helps`, `file.name`, `transport_override`, `fix.message`, `related`, and `doc_url`) neutralize C0/DEL/C1 control bytes, and OSC 8 link URLs strip all control bytes (including ESC and BEL).

### Fix-It Inline Carets, Notes & Soft-Wrapping

Single-line Fix-It diff previews render column-aligned inline caret rows (`---` in `DiffRemoved` / `+++` in `DiffAdded`) directly beneath the changed range `[caret_start_col, caret_end_col)`. When `cfg.max_width > 0`, note and help lines soft-wrap cleanly on word boundaries, preserving the 6-space continuation indent (`"      "`) beneath `Note: ` / `Help: `. Setting `cfg.max_width = 0` disables wrapping.
