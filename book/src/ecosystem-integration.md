# Ecosystem Integration Recipes

These recipes map real error types across `fol-libs` packages directly into `libdiag`.

## `libdata` (`core::DataError`)

```fol
fun from_data_error(file_id: int, err[bor]: core::DataError): libdiag::Diagnostic = {
    var sp: libdiag::Span = libdiag::span_new(file_id, err.span.start, err.span.end);
    var[mut] d: libdiag::Diagnostic = libdiag::diag_error(err.message)
        .with_code(core::error_kind_name(err.kind))
        .with_primary(sp, err.message);
    if (.len(err.path) > 0) {
        d = d.with_note("at path: " + err.path);
    };
    return d;
};
```

## `libbash` (`diag::Diag` with Opener Span)

```fol
fun from_bash_diag(file_id: int, found[bor]: bdiag::Diag): libdiag::Diagnostic = {
    var[mut] sev: libdiag::Severity = libdiag::Severity::Error;
    if (found.severity == bdiag::SEVERITY_WARNING) {
        sev = libdiag::Severity::Warning;
    };
    var sp: libdiag::Span = libdiag::span_new(file_id, found.span.start, found.span.stop);
    var[mut] d: libdiag::Diagnostic = libdiag::diag_new(sev, found.message)
        .with_primary(sp, found.message);
    if (found.opener.start >= 0 and found.opener.start != found.span.start) {
        var op_sp: libdiag::Span = libdiag::span_new(file_id, found.opener.start, found.opener.stop);
        d = d.with_secondary(op_sp, "opened here");
    };
    var wanted: vec[str] = bdiag::expected_text(found);
    if (.len(wanted) > 0) {
        d = d.with_help("expected `" + std::strn::join([bor]wanted, "`, `") + "`");
    };
    return d;
};
```

## `libregx` (`ast::Error`)

```fol
pro render_regex_error(err[bor]: ast::Error, pol[bor]: libcolr::ColorPolicy): str = {
    var cache: libdiag::SourceCache = libdiag::cache_add(libdiag::cache_new(), "<regex>", err.pattern);
    var sp: libdiag::Span = libdiag::span_new(0, err.offset, err.offset + 1);
    var d: libdiag::Diagnostic = libdiag::diag_error(err.message)
        .with_code("regex")
        .with_primary(sp, err.message);
    var cfg: libdiag::RenderConfig = libdiag::render_config_default();
    return libdiag::render_styled([bor]d, [bor]cache, [bor]cfg, pol);
};
```

## `libluna` (Line-Only Script Errors)

```fol
fun from_lua_error(cache[bor]: libdiag::SourceCache, file_id: int, line_no: int, msg: str): libdiag::Diagnostic = {
    var[mut] d: libdiag::Diagnostic = libdiag::diag_error(msg);
    when (libdiag::cache_get(cache, file_id)) {
        on(file) {
            var sp: libdiag::Span = libdiag::line_content_span([bor]file, line_no);
            d = d.with_primary(sp, "raised here");
        }
        * {}
    };
    return d;
};
```

## `libargs` (`ArgError` + Argv `Snapshot`)

```fol
fun from_arg_error(argv[bor]: vec[str], err[bor]: libargs::ArgError): opt[libdiag::Diagnostic] = {
    var snap: libdiag::Snapshot = libdiag::snapshot_of(argv);
    var transport: str = err.command_path + ": " + err.detail;
    var[mut] help_opt: opt[str] = nil;
    if (.len(err.suggestion) > 0) {
        help_opt = "did you mean '" + err.suggestion + "'?";
    };
    when (libdiag::index_of([bor]snap, err.subject)) {
        on(idx) {
            return libdiag::snapshot_diag([bor]snap, idx, transport, "unexpected argument", help_opt);
        }
        * {
            if (.len(err.subject) == 2 and std::strn::starts_with(err.subject, "-")) {
                var ch: str = std::strn::sub(err.subject, 1, 1);
                return libdiag::snapshot_diag_option([bor]snap, ch, transport, "unknown option", help_opt);
            };
            return nil;
        }
    };
};
```

## `libvine` (Config Validation + Fix-It + SARIF)

```fol
var fix: libdiag::FixSuggestion = libdiag::fix_single(
    "assign non-overlapping /24 prefix",
    libdiag::Applicability::HasPlaceholders,
    second_prefix_span,
    "10.42.2.0/24"
);
var d: libdiag::Diagnostic = libdiag::diag_error("overlapping allowed_peers overlay prefix")
    .with_code("V-4")
    .with_doc_url("https://vine.docs/errors/V-4")
    .with_primary(second_prefix_span, "overlaps with previously claimed prefix 10.42.1.0/24")
    .with_secondary(first_prefix_span, "first claimed by peer `alpha` here")
    .with_fix(fix);
```
