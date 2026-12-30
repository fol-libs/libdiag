# Fix-Its & Machine Exports

## Structured Fix-Its (`src/fix.fol`)

A `FixSuggestion` pairs a human description and an `Applicability` level (`MachineApplicable`, `MaybeIncorrect`, `HasPlaceholders`, `Unspecified`) with one or more `TextEdit { span, replacement }` records.

### Safe Programmatic Application

`apply_fixes(source, [bor]edits)`, `apply_fixes_for_file([bor]file, [bor]edits)`, and `apply_suggestion(source, [bor]fix)` return `str / DiagError`:

1. Validates all edits share a single `file_id` (and match `file.id` in `apply_fixes_for_file`, rejecting mismatches with `DiagErrorKind::InvalidFileId`).
2. Validates every edit has `0 <= start <= end <= .len(source)` (`DiagErrorKind::SpanOutOfBounds`).
3. Validates `start` and `end` lie on UTF-8 scalar boundaries via `libunic::utf8::is_char_boundary` (`DiagErrorKind::InvalidUtf8Boundary`).
4. Stable-sorts edits by `(start asc, end asc)` and checks adjacent pairs with `edits_overlap`:
   - Rejects overlapping half-open spans, zero-width insertions strictly inside another edit, and duplicate zero-width insertions at the exact same offset (`DiagErrorKind::OverlappingEdits`).
   - Permits touching edits where at least one edit is non-empty (`[a, b)` followed by `[b, c)`).
5. Splices all edits in a single `O(N + E)` forward pass into a pre-reserved `vec[u8]` buffer.

### Inline Diff Previews

`build_fix_preview` / `build_fix_preview_for_charset` filters edits for a `SourceFile`, groups adjacent or CRLF/EOL-crossing edits safely into hunks, and returns sanitized `FixDiffLine` records (`kind = 1` removed `-`, `kind = 2` added `+`) with tabs expanded, control characters neutralized, and exact `caret_start_col`/`caret_end_col` ranges for single-line inline caret highlights.

## Zero-Dependency Machine Exports (`src/export.fol`)

`src/export.fol` contains a self-contained `O(N)` byte-buffered RFC 8259 JSON serializer (`json_escape_str` escaping `"`, `\`, `\b`, `\f`, `\n`, `\r`, `\t`, every control byte `< 0x20` as `\u00XX` lowercase hex, and replacing any invalid UTF-8 byte sequence with `U+FFFD`), avoiding any circular dependency on `libdata`.

### Native `libdiag` JSON

- `export_json(diag, cache)` emits a structured JSON object with `severity`, `code`, `message`, `doc_url`, resolved `labels` (clamped byte offsets + 1-based line/col), `notes`, `helps`, `fixes` (with edit spans clamped against cached files), and `related`.
- `export_report_json(rep, cache)` wraps a `Report` as `{"version":"0.1.0","diagnostics":[...]}`.

### SARIF 2.1.0

```fol
var sarif: str = libdiag::export_sarif(
    [bor]rep,
    [bor]cache,
    "my-linter",
    "0.1.0",
    "https://example.org/my-linter"
);
```

- Sets `"$schema": "https://json.schemastore.org/sarif-2.1.0.json"` and `"version": "2.1.0"`.
- Deduplicates rule IDs into `runs[0].tool.driver.rules` and backfills `helpUri` if a later diagnostic with the same code supplies `doc_url`.
- Maps `Error -> "error"`, `Warning -> "warning"`, and `Note | Help | Advice | Custom -> "note"`.
- Emits 1-based `startLine`/`startColumn`/`endLine`/`endColumn` plus 0-based `byteOffset`/`byteLength` in `physicalLocation.region`.
- Maps secondary labels and `related` entries to `relatedLocations`, omits `FixSuggestion`s with zero valid `artifactChanges`, and emits `notes`/`helps` in `properties` when non-empty.

### LSP 3.17 Diagnostic JSON

```fol
var lsp_array: str = libdiag::export_report_lsp_json([bor]rep, [bor]cache, "file:///workspace/app.fol");
```

- Emits 0-based `range.{start, end}.{line, character}` where `character` is exact UTF-16 code units via `libunic::utf16::utf16_len_of_bytes` (surrogate pairs such as `🚀` count as 2 units).
- Maps `severity` via `lsp_severity_code` (`Error = 1`, `Warning = 2`, `Note = 3`, `Help | Advice | Custom = 4`).
- Includes `code`, `codeDescription.href` (when `doc_url` is set), and `relatedInformation` (falling back to `diag.message` for empty secondary label messages, and deriving distinct `file://` URIs for secondary files rather than stamping them with `default_uri`).
