# Acknowledgments

`libdiag` is a pure-FOL diagnostic engine whose architecture, geometry, terminal discipline, and export formats draw directly from the following upstream projects, standards, and sibling libraries:

| Project / Standard | Elements Adopted in `libdiag` |
|---|---|
| **[`zesterer/ariadne`](https://github.com/zesterer/ariadne)** | Box-drawing geometry (`╭─[ file:line:col ]`, `│`, `──┬─`, `╰──`, `───╯`), non-crossing inline label stem routing, multi-line gutter tracks, and `CharSet::Unicode` / `Ascii` / `Compact` glyph presets. |
| **[`zkat/miette`](https://github.com/zkat/miette)** | Rich `Diagnostic` metadata model (`code`, `doc_url`, `help`, `note`, `related`, `Advice` severity), OSC 8 clickable documentation links, and multi-severity presentation. |
| **[`brendanzab/codespan-reporting`](https://github.com/brendanzab/codespan-reporting)** | `Primary` vs. `Secondary` label styles, multi-file `SourceCache` with `O(log L)` line-start binary search, context window merging with gap elision, and panic-free span clamping. |
| **[`rust-lang/annotate-snippets`](https://github.com/rust-lang/annotate-snippets)** | Compiler-grade `Applicability` taxonomy (`MachineApplicable`, `MaybeIncorrect`, `HasPlaceholders`, `Unspecified`) and inline `- old` / `+ new` Fix-It diff preview rendering. |
| **`oslo` Diagnostics (`oslo-base/src/diag.rs`)** | Transport-vs.-drawn-face split (`TransportFirst` mode emitting the exact transport line as line 1), explicit truecolor `38;2;r;g;b` / `38:2::r:g:b` palettes immune to `OSC 4` / `pywal` overrides, `NO_COLOR > CLICOLOR_FORCE` + `isatty(2)` decoupling of color from box drawing, argv `Snapshot` word/sub-word/flag-cluster spans, `floor_char_boundary`, 1 MiB capped file loading, and indent-skipping line spans. |
| **[OASIS SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)** | Schema-conformant `runs`, deduplicated `tool.driver.rules`, `results`, 1-based line/column + 0-based byte `region` metadata, `relatedLocations`, and `fixes[].artifactChanges[].replacements[]`. |
| **[LSP 3.17 Specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)** | 0-based `Range` and UTF-16 code-unit `Position`, `DiagnosticSeverity` (`1..4`), `codeDescription.href`, and `relatedInformation`. |
| **[`fol-libs/libcolr`](https://github.com/fol-libs/libcolr)** | Allocation-light `Color`, `Style`, `ColorPolicy`, OSC 8 hyperlinks, and `strip_ansi` powering the `strip_ansi(styled) == plain` structural invariant. |
| **[`fol-libs/libunic`](https://github.com/fol-libs/libunic)** | Unicode 16.0.0 UTF-8 boundary checks, UAX #29 extended grapheme cluster segmentation, UAX #11 / UTS #51 display widths, UTF-16 LSP column conversion, and control-character classification. |
