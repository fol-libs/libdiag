# Introduction

`libdiag` is a pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`, `kind = "lib"`) source diagnostic renderer, Fix-It diff engine, argv snapshot builder, and RFC 8259 JSON / SARIF 2.1.0 / LSP 3.17 exporter.

It replaces ad-hoc `"file:line:col: message"` formatting across parsers, compilers, linters, config validators, regex engines, shells, and CLIs with a single, panic-free engine built on bundled `std`, [`libcolr@v0.1.0`](https://github.com/fol-libs/libcolr), and [`libunic@v0.1.0`](https://github.com/fol-libs/libunic).

## Core Design Pillars

1. **Pure Core, Thin Effectful Shell:** Types, formal proofs, source indexing, snapshots, fluent builders, Fix-It application, layout construction, plain/transport rendering, and JSON/SARIF/LSP export are 100% pure `fun[exp]`. Only ANSI painting (`render_styled`, `render_report_styled`) and OS environment / file / stderr operations (`src/os.fol`) use `pro[exp]`.
2. **Non-Recursive Value Types (`fol_model = "memo"`):** All public records (`Diagnostic`, `RelatedDiag`, `Report`, `SourceCache`, `LayoutDoc`) are flat value types living directly in the root `libdiag::*` namespace with zero `ali[exp]` wrappers.
3. **Unified Layout IR (`strip_ansi(styled) == plain`):** Both `render_plain` and `render_styled` consume the identical pure `LayoutDoc`, guaranteeing by construction that stripping ANSI/OSC 8 escape sequences from styled output produces the exact plain output byte-for-byte.
4. **Total, Panic-Free Execution:** Reversed spans, negative or huge out-of-bounds offsets, unknown `file_id`s, empty files, mid-UTF-8 byte offsets, and embedded ANSI escape bytes never panic and never corrupt terminal state.
5. **Formal Invariant Proofs:** Eight `thm[exp]` proofs in `src/types.fol` verify offset clamping, span normalization, gutter width monotonicity, tab-stop advancement, context-window coverage, LSP severity bounds, and interval overlap symmetry with zero `admit;`.

## Acyclic Module Architecture

| Layer | Module | Responsibility |
|---|---|---|
| L0 | `src/lib.fol`, `src/types.fol` | Package imports, constants (`VERSION`, `DEFAULT_TAB_WIDTH`, `DEFAULT_MAX_FILE_BYTES`), canonical enums/records, and 8 `thm[exp]` formal proofs. |
| L1 | `src/source.fol`, `src/snapshot.fol` | Multi-file `SourceCache`, `O(log L)` line indexing, UTF-8/UTF-16/display-col projection, control neutralization, and `Snapshot` argv/line helpers. |
| L2 | `src/builder.fol`, `src/fix.fol` | Fluent `Diagnostic`/`Label`/`RelatedDiag`/`Report`/`Snapshot` builders, safe `apply_fixes`, and sanitized diff-preview hunks. |
| L3 | `src/theme.fol`, `src/layout.fol` | `CharSet` glyphs, 5 `DiagTheme` presets, `RenderConfig`, and the pure `LayoutDoc` layout engine. |
| L4 | `src/render.fol`, `src/export.fol` | Plain, transport, and styled ANSI renderers; zero-dependency RFC 8259 JSON, SARIF 2.1.0, and LSP 3.17 exporters. |
| L5 | `src/os.fol` | `DiagMode`, `DiagEnv`, `NO_COLOR > CLICOLOR_FORCE` + `isatty(2)` policy resolution, 1 MiB capped UTF-8 file loading, and stderr emission. |
