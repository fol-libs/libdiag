# Data Model, Sources & Snapshots

## Canonical Types (`src/types.fol`)

All public types live directly under `libdiag::*`:

- **Severities (`Severity`):** `Error`, `Warning`, `Note`, `Help`, `Advice`, and `Custom(str)`.
- **Labels (`Label` & `LabelStyle`):** `Primary` or `Secondary`, carrying a half-open byte `Span { file_id, start, end }`, message, optional `order`/`priority`, and optional explicit `libcolr::Color` override.
- **Diagnostics (`Diagnostic`, `RelatedDiag`, `Report`):** Flat non-recursive records holding `severity`, `code`, `message`, `transport_override`, `doc_url`, `labels`, `notes`, `helps`, `fixes`, and `related`.
- **Errors (`DiagError` & `DiagErrorKind`):** Typed failure reporting for Fix-It application and capped file loading (`InvalidFileId`, `SpanOutOfBounds`, `InvalidUtf8Boundary`, `OverlappingEdits`, `FileTooLarge`, `FileReadFailed`, `InvalidUtf8File`).

## Formal Proofs (`thm[exp]`)

`src/types.fol` exports eight mechanically verified theorems (zero `admit;`):

- `clamp_offset_in_bounds`: `0 <= clamp_offset(off, len) <= len`
- `span_norm_ordered`: `0 <= span_norm_lo <= span_norm_hi <= len`
- `gutter_width_min_two` and `gutter_width_monotone_step`
- `tab_stop_strictly_advances`: `col < next_tab_stop(col, tw) <= col + tw`
- `context_window_covers_line`: `ctx_window_start <= line <= ctx_window_end`
- `lsp_severity_valid`: `1 <= lsp_severity_code(tag) <= 4`
- `intervals_overlap_symmetric`

## Multi-File `SourceCache` (`src/source.fol`)

`SourceCache` indexes every file once on insertion (`cache_add` / `cache_add_with_uri`), recording sorted byte offsets of every line start for LF (`\n`), CRLF (`\r\n` treated as a single newline), and lone CR (`\r`).

```fol
var cache: libdiag::SourceCache = libdiag::cache_add_with_uri(
    libdiag::cache_new(),
    "main.fol",
    "file:///workspace/main.fol",
    "aé中🚀z\nsecond line\n"
);
```

Key guarantees:

- **`O(log L)` line lookup:** `file_line_of_offset` uses binary search over `line_starts`, clamping OOB offsets safely.
- **UTF-8 boundary safety:** `floor_char_boundary`, `ceil_char_boundary`, and `clamp_span` snap arbitrary byte offsets onto valid UTF-8 scalar boundaries without panicking.
- **Zero-cell drift column math:** `expand_display_line_for_charset` and `display_col_of_offset` share `step_grapheme_cols` over `libunic::grapheme::next_grapheme_range_with` and `libunic::width::grapheme_width_with`. Tabs expand via `next_tab_stop`, and C0/DEL/C1 control bytes (`libunic::props::is_control`) are neutralized to width-1 `U+FFFD` (`CharSet::Unicode`) or `?` (`CharSet::Ascii` / `CharSet::Compact`).
- **Four coordinate projections (`byte_to_pos`):** Returns `TextPos` with `byte_offset`, 1-based `line`, 1-based scalar `col`, 0-based UTF-16 `utf16_col` (surrogate pairs count as 2 units for LSP 3.17), and 0-based terminal `display_col`.

## Argv `Snapshot` & Script Line Helpers (`src/snapshot.fol`, `src/builder.fol`)

CLI tools without source files can point directly at offending command-line words, sub-word slices, or short flag characters inside clusters:

```fol
var words: vec[str] = { "ulimit", "-aZ" };
var snap: libdiag::Snapshot = libdiag::snapshot_of([bor]words);
var cache: libdiag::SourceCache = libdiag::snapshot_to_cache([bor]snap, "ulimit");
var diag_opt: opt[libdiag::Diagnostic] = libdiag::snapshot_diag_option(
    [bor]snap,
    "Z",
    "oslo: ulimit: -Z: invalid option",
    "not an option here",
    "usage: ulimit [-HS]"
);
```

- `index_of_positional(snap, n)` skips `argv[0]` and flags before `--`, treating lone `-` and every token after `--` as positional.
- `index_of_flag_char(snap, ch)` locates short flags inside clusters like `-aZ` while ignoring `--long`, lone `-`, and post-`--` arguments.
- `span_within(snap, word_idx, rel_start, rel_end)` targets sub-word slices (such as `nmae` inside `a,b,nmae`) and falls back to the full word span on invalid ranges.
- `find_literal_in_line` and `line_content_span` (skipping leading spaces and tabs) support config and embedded-script diagnostics.
