# Themes, ANSI Invariant & OS Policy

## Truecolor Theme Immunity (`src/theme.fol`)

Terminal color schemes (`OSC 4` / `pywal`) routinely remap ANSI-16 and xterm-256 palette slots, making semantic red/yellow/blue diagnostics unreadable or misleading. All four colored `libdiag` themes use explicit sRGB `libcolr::Color` truecolor (`truecolor(r, g, b)` / `color_rgb(r, g, b)`) with zero ANSI-16 or 256-color indices:

| Preset | Description |
|---|---|
| `diag_theme_default()` | `oslo`-inspired truecolor sRGB palette legible on both dark and light backgrounds (`(215,95,95)` error, `(235,195,90)` warning, `(115,175,235)` note/secondary, `(135,215,175)` help, `(148,148,148)` gutter) with a 6-color `accent_cycle`. |
| `diag_theme_ariadne()` | Classic Ariadne-inspired coral/cyan/amber/mint truecolor tones. |
| `diag_theme_vivid()` | High-contrast neon truecolor palette. |
| `diag_theme_nord()` | Polar Nord truecolor palette. |
| `diag_theme_monochrome()` | Pure typographic styling (`bold`, `dimmed`, `italic`, `underline`) emitting zero RGB color codes. |

`[CODE]` badges and `PrimaryLabel` underlines automatically match the diagnostic's `Severity` color (Error red, Warning yellow, Note blue, Help mint, Advice purple, Custom magenta), while `diag_theme_monochrome()` emits zero RGB values. When `cfg.hyperlinks` is `true` and `diag.doc_url` is non-empty, styled output wraps the URL in an OSC 8 terminal hyperlink via `libcolr::ColoredString::link` with all control bytes stripped from the target URL.

## The Structural ANSI Invariant

Across every theme, `CharSet`, `RendererStyle`, `ColorPolicy` (`SGR_COLON`, `SGR_LEGACY`, `policy_plain`), and OSC 8 hyperlink configuration:

```fol
libcolr::strip_ansi(libdiag::render_styled([bor]diag, [bor]cache, [bor]cfg, [bor]pol))
    == libdiag::render_plain([bor]diag, [bor]cache, [bor]cfg)
```

## Hosted OS Shell & `oslo` TTY Discipline (`src/os.fol`)

`src/os.fol` decouples **box drawing** (`draw_rich`) from **colorization** (`color_policy`), evaluated against `stderr` (`std::term::isatty(2)`):

1. **Box drawing (`resolve_diag_draw`):**
   - `DiagMode::Always` -> `true`
   - `DiagMode::Never` -> `false`
   - `DiagMode::Auto` -> honors `DIAG_STYLE=always` / `DIAG_STYLE=never` (case- and whitespace-insensitive), otherwise `std::term::isatty(2)`.
2. **Color policy (`resolve_diag_policy_from_env`):**
   - `libcolr::OVERRIDE_FORCE_OFF` or any non-empty `NO_COLOR` **always** returns `libcolr::policy_plain()`, strictly overriding `CLICOLOR_FORCE` and `FORCE_COLOR`. An empty `NO_COLOR=""` does not disable color.
   - Otherwise delegates to `libcolr::detect_policy_from_env` (`CLICOLOR=0`, `CLICOLOR_FORCE`, `FORCE_COLOR`, `TERM`, `COLORTERM`, `stderr_is_tty`, `override_mode`).
3. **Strict Pipe Safety (`format_for_env` / `emit_stderr` / `emit_report_stderr`):**
   - When `draw_rich == false` (piped stderr or `DiagMode::Never`), `libdiag` always emits the single-line plain `render_transport(diag, cache) + "\n"` with zero box glyphs and zero ANSI escape sequences — even when `CLICOLOR_FORCE=1`.
   - When `draw_rich == true` and `NO_COLOR=1`, `libdiag` draws the rich box with zero ANSI escape sequences.
   - `emit_report_stderr` returns `false` without writing when `rep.diagnostics` is empty, and `true` when one or more diagnostics are emitted.

## Capped File Loading (`load_file_capped`)

`load_file_capped([mut, bor]cache, path, max_bytes)` streams files in 8 KiB chunks up to `max_bytes` (defaulting to `DEFAULT_MAX_FILE_BYTES = 1048576`, 1 MiB when `<= 0`):

- Rejects missing paths and directories with `DiagErrorKind::FileReadFailed`.
- Rejects files exceeding the byte cap (both via `fstat` and chunk accounting) with `DiagErrorKind::FileTooLarge`.
- Validates strict UTF-8 via `libunic::utf8::is_valid`, rejecting binary/invalid files with `DiagErrorKind::InvalidUtf8File`.
