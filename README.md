# `libdiag`

A pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`, `kind = "lib"`) multi-file source diagnostic renderer, Fix-It diff engine, argv snapshot builder, and RFC 8259 JSON / SARIF 2.1.0 / LSP 3.17 exporter.

`libdiag` depends only on bundled `std`, [`libcolr@v0.1.0`](https://github.com/fol-libs/libcolr), and [`libunic@v0.1.0`](https://github.com/fol-libs/libunic) — zero C dependencies and no executable target.

## Features

- **Multi-file rich rendering:** Single-line, multi-label, overlapping same-line (stacked non-crossing tiers), multi-line & interleaved multi-line gutter tracks (`╭─▶`, `╭─╮`, `┼` crossings, `│`, `╰──▲`), zero-width/EOF carets (`▲`/`^`), context windows with trimmed gap-skip rows (`·`), word-wrapped notes/helps (`max_width`), and `Unicode` / `Ascii` / `Compact` charsets.
- **Unicode-exact & escape-safe rendering:** Tabs, CJK wide glyphs, combining marks, ZWJ emoji, and neutralized C0/DEL/C1 control characters across source text, metadata fields, and OSC 8 URLs share a single `libunic` walker with 0-cell drift.
- **Truecolor theme immunity & ANSI invariant:** Five built-in themes (`default`, `ariadne`, `vivid`, `nord`, `monochrome`) with severity-matched `[CODE]` and primary underlines built on `libcolr::ColorPolicy`, structurally guaranteeing `libcolr::strip_ansi(styled) == plain`.
- **Transport vs. Drawn Face (`oslo` discipline):** Pipes receive exact single-line POSIX/GCC transport lines (`file:line:col: error[E001]: msg`); interactive TTYs receive rich boxes with `NO_COLOR` strictly overriding `CLICOLOR_FORCE` and `FORCE_COLOR`.
- **Argv `Snapshot` diagnostics:** Point directly at offending CLI words, sub-word slices (`cols a,b,nmae`), or short flag characters inside clusters (`ulimit -aZ`).
- **Actionable Fix-Its:** Structured `FixSuggestion` / `TextEdit` records with compiler applicability levels, inline `- old` / `+ new` diff previews with column carets (`---`/`+++`) and multi-file `in <file>:` headers, plus safe `apply_fixes` / `apply_fixes_for_file` rejecting mismatches, overlaps, OOB offsets, and mid-UTF-8 cuts.
- **Zero-dependency machine exports:** Self-contained UTF-8-safe RFC 8259 serializer for native JSON, **SARIF 2.1.0** (with rule `helpUri` backfill and `properties`), and **LSP 3.17** (UTF-16 columns & distinct multi-file URIs).
- **Verified core invariants:** Eight `thm[exp]` formal proofs checked by `fol code check` with zero `admit;`.

## Dependency (`build.fol`)

```fol
build.add_dep({
    alias = "libdiag",
    source = "git",
    target = "git+https://github.com/fol-libs/libdiag.git",
    version = "tag:v0.2.0",
});
```

## Quickstart

```fol
use std: pkg = {"std"};
use libcolr: pkg = {"libcolr"};
use libdiag: pkg = {"libdiag"};

pro[] example(): non = {
    var src: str = "fun add(a: int, b: str): int = {\n    return a + b;\n}\n";
    var cache: libdiag::SourceCache = libdiag::cache_add(libdiag::cache_new(), "calc.fol", src);
    var fix: libdiag::FixSuggestion = libdiag::fix_single(
        "convert `b` to `int`",
        libdiag::Applicability::MachineApplicable,
        libdiag::span_new(0, 48, 49),
        "std::strn::to_int(b, 0)"
    );
    var diag: libdiag::Diagnostic = libdiag::diag_error("mismatched types in binary expression")
        .with_code("E0308")
        .with_doc_url("https://fol.dev/errors/E0308")
        .with_secondary(libdiag::span_new(0, 44, 45), "left operand has type `int`")
        .with_primary(libdiag::span_new(0, 48, 49), "expected `int`, found `str`")
        .with_fix(fix);

    var cfg: libdiag::RenderConfig = libdiag::render_config_default();
    var pol: libcolr::ColorPolicy = libcolr::policy_truecolor();
    var _out: str = std::io::echo_str(libdiag::render_styled([bor]diag, [bor]cache, [bor]cfg, [bor]pol));

    var rep: libdiag::Report = libdiag::report_new().push_diag(diag);
    var _sarif: str = libdiag::export_sarif([bor]rep, [bor]cache, "mytool", "0.1.0", "https://example.org");
    return;
};
```

## Development (`oslo make`)

| Recipe | Description |
|---|---|
| `oslo make fmt` | Format all `.fol` sources |
| `oslo make fmt-check` | Fail if any `.fol` file is unformatted |
| `oslo make check` | Typecheck all modules and verify all `thm[exp]` proofs |
| `oslo make test` | Run all 8 unit, golden, theme, export, OS, and adversarial suites |
| `oslo make verify` | Full local gate (`fmt-check`, `check`, `test`) |
| `oslo make build` | Build static archive `.fol/install/lib/liblibdiag.a` |

## Documentation & Credits

- **Reference Book:** [`book/`](book/src/SUMMARY.md) (build with `mdbook build book`)
- **Acknowledgments:** [`ACKNOWLEDGMENT.md`](ACKNOWLEDGMENT.md)
- **License:** MIT ([`LICENSE`](LICENSE))
