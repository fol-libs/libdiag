# Fix-Its & Machine Exports

## Structured Fix-Its (`src/fix.fol`)

A `FixSuggestion` pairs a human description and an `Applicability` level (`MachineApplicable`, `MaybeIncorrect`, `HasPlaceholders`, `Unspecified`) with one or more `TextEdit { span, replacement }` records.

### Safe Programmatic Application

`apply_fixes(source, [bor]edits)` and `apply_suggestion(source, [bor]fix)` return `str / DiagError`:

1. Validates every edit has `0 <= start <= end <= .len(source)` (`DiagErrorKind::SpanOutOfBounds`).
2. Validates `start` and `end` lie on UTF-8 scalar boundaries via `libunic::utf8::is_char_boundary` (`DiagErrorKind::InvalidUtf8Boundary`).
3. Stable-sorts edits by `(start asc, end asc)` and checks adjacent pairs with `edits_overlap`:
   - Rejects overlapping half-open spans, zero-width insertions strictly inside another edit, and duplicate zero-width insertions at the exact same offset (`DiagErrorKind::OverlappingEdits`).
   - Permits touching edits where at least one edit is non-empty (`[a, b)` followed by `[b, c)`).
4. Splices all edits in a single `O(N + E)` forward pass into a pre-reserved `vec[u8]` buffer.

### Inline Diff Previews

`build_fix_preview` / `build_fix_preview_for_charset` filters edits for a `SourceFile`, groups adjacent or overlapping-line edits into hunks, and returns sanitized `FixDiffLine` records (`kind = 1` removed `-`, `kind = 2` added `+`) with tabs expanded and control characters neutralized identically to source lines.

## Zero-Dependency Machine Exports (`src/export.fol`)

`src/export.fol` contains a self-contained RFC 8259 JSON serializer (`json_escape_str` escaping `"`, `\`, `\b`, `\f`, `\n`, `\r`, `\t`, and every other control byte `< 0x20` as `\u00XX` lowercase hex while preserving UTF-8 bytes verbatim), avoiding any circular dependency on `libdata`.

### Native `libdiag` JSON

- `export_json(diag, cache)` emits a structured JSON object with `severity`, `code`, `message`, `doc_url`, resolved `labels` (byte offsets + 1-based line/col), `notes`, `helps`, `fixes`, and `related`.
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
- Deduplicates rule IDs into `runs[0].tool.driver.rules` (attaching `helpUri` when `doc_url` is set).
- Maps `Error -> "error"`, `Warning -> "warning"`, and `Note | Help | Advice | Custom -> "note"`.
- Emits 1-based `startLine`/`startColumn`/`endLine`/`endColumn` plus 0-based `byteOffset`/`byteLength` in `physicalLocation.region`.
- Maps secondary labels and `related` entries to `relatedLocations`, and `FixSuggestion`s to `fixes[].artifactChanges[].replacements[]`.

### LSP 3.17 Diagnostic JSON

```fol
var lsp_array: str = libdiag::export_report_lsp_json([bor]rep, [bor]cache, "file:///workspace/app.fol");
```

- Emits 0-based `range.{start, end}.{line, character}` where `character` is exact UTF-16 code units via `libunic::utf16::utf16_len_of_bytes` (surrogate pairs such as `🚀` count as 2 units).
- Maps `severity` via `lsp_severity_code` (`Error = 1`, `Warning = 2`, `Note = 3`, `Help | Advice | Custom = 4`).
- Includes `code`, `codeDescription.href` (when `doc_url` is set), and `relatedInformation`.
