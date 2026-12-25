# blood-html-template

A pure-Blood (`caps: []`, zero external dependencies), context-aware HTML templating engine modeled on Go's `html/template` — built for Blood `v0.0.20` and designed for clean upstream incorporation into Blood (`anomalyco/blood#517`, `anomalyco/blood#2562`).

## Highlights

- **Compile-time context-aware auto-escaping (`seal()`):** Tracks browser parser state across HTML text, quoted & unquoted attributes, URL attributes (`href`, `src`, `action`, `formaction`, `poster`, `xlink:href`, etc.), `srcset`/`imagesrcset`, `<script>` (values, strings, ES6 template literals, regex-vs-division `/`), `on*` event attributes (composed `[JsText, HtmlAttr]` / `[JsValue, HtmlAttr]`), `<style>` & `style="..."` (including 3-stage `[UrlFilter, CssText, HtmlAttr]` inside `url(...)`), RCDATA (`<textarea>`, `<title>`), `<meta http-equiv="refresh">`, and HTML comments (stripped at `seal()`).
- **Fail-closed security:** Rejects dynamic tag/attribute names (`<{{.}}>`, `<div {{.}}="x">`), conditional attribute names before `=` (`<a {{if .X}}href{{else}}title{{end}}="{{.}}">`), names split across template chunks, partial URL schemes around actions, `srcdoc="{{.}}"`, dynamic `<script type="{{.}}">`, `<script type="importmap">` / `speculationrules` interpolations, dynamic `<meta charset>`, unsafe `<meta content>` interpolations, literal NUL bytes, `</script>` inside JS strings/comments, JavaScript template expressions (`${...}`), ambiguous branch joins (`if`/`else`, quote-toggling `range`), and context-changing recursive templates at `seal()` time; parenthesizes negative top-level JS numbers (`(-1)`) to prevent `--1` syntax hazards.
- **Ergonomic data & resource budgets:** Pass `@derive(std.Json)` structs directly via `render_struct<T: std.Json>` / `Value.encode<T>`, assemble mixed view models with `Value.builder()`, and set output, loop, and recursion limits via `RenderOptions` with atomic `errdefer out.truncate(mark)` rollback.
- **Reusable rendering buffers.** Allocation tests cover direct table rendering and `len` on both `Value` and `std.json.Value` inputs after warmup. Functions that construct new values, formatting, and buffer growth can still allocate.
- **Bytecode VM + AVX2 SIMD escapers:** Single coalesced `lit_slab`, fused `EmitLitField1Html` super-instructions, direct borrowed-row list loops, per-PC Monomorphic Row PIC, and hybrid `u8x32` bitmask-draining SIMD escapers using `std.bytes.find_stop_nibble` + `SpareWriter`.
- **Battle-tested against real Go `html/template` code:** Verified against Go `1.27.5` `html/template` (100% byte-for-byte parity on a 4,317-byte real production [Fold](https://github.com/grierj/fold) page combining `base.html` + 8 partials + page overrides, with 75/75 non-reflection Fold pages parsing and sealing cleanly).

## Quick Start

```blood
namespace app

pub fn render_page() -> str fails { html_template.Error } {
    let t = html_template.Templates.new()
    t.add("layout", """
        <!DOCTYPE html>
        <html>
        <head><title>{{block "title" .}}{{.Title}}{{end}}</title></head>
        <body>
          <h1>{{.Title}}</h1>
          <ul>{{range .Links}}<li><a href="{{.URL}}">{{.Label}}</a></li>{{end}}</ul>
          <script>window.__INIT__ = {{.Meta}};</script>
        </body>
        </html>
    """)?
    let sealed = t.seal()?

    let data = html_template.Value.map([
        ("Title", html_template.Value.str("Hello <Blood> & Friends")),
        ("Links", html_template.Value.list([
            html_template.Value.map([
                ("URL", html_template.Value.str("https://example.com/?a=1&b=2")),
                ("Label", html_template.Value.str("Safe Link")),
            ]),
            html_template.Value.map([
                ("URL", html_template.Value.str("javascript:alert(1)")),
                ("Label", html_template.Value.str("Blocked Link")),
            ]),
        ])),
        ("Meta", html_template.Value.map([
            ("tag", html_template.Value.str("</script>")),
        ])),
    ])

    sealed.render("layout", data)?.into_str()
}
```

### `@derive(std.Json)` Structs, `Value.Builder`, & `RenderOptions`

```blood
@derive(std.Json)
pub struct UserCard {
    pub name: str
    pub score: i64
    pub profile_url: str
}

let s = html_template.compile("<a href=\"{{.profile_url}}\">{{.name}} ({{.score}})</a>")?
let card = UserCard { name: "Grace", score: 99, profile_url: "https://example.com" }
let html = s.render_struct("main", card)?

// Or mix @derive(std.Json) structs with trusted Safe* wrappers via Value.builder():
let b = html_template.Value.builder()
b.set_html("badge", html_template.SafeHtml.raw_trusted("<b>PRO</b>"))
b.set_json("user", card)?
b.set_int("count", 7)
let opts = html_template.RenderOptions { max_output_bytes: 65_536, max_loop_iterations: 10_000, strict_vars: true }
let profile = html_template.compile("{{.badge}} {{.user.name}} ({{.count}})")?
let out = profile.render_with("main", b.finish(), opts)?
```

### Rendering behavior

- With `strict_vars: true`, an evaluated field lookup that misses returns `UnknownVar`, including in conditions and nested paths. A present field containing `null` is valid. The builtins `and` and `or` stop as soon as the result is known.
- Within a named template, `$` refers to the argument passed to that template. A `with` or `range` inside it changes `.` and preserves `$`.
- `max_output_bytes` counts new bytes per render, including escaping and literal markup. An exact fit succeeds. Zero permits only empty output. An oversized write fails with `OutputTooLarge` before the buffer grows past the limit, and a failed render restores the caller's original bytes.
- Each escape scratch buffer is bounded by the remaining output allowance. Each formatting or escaping builtin (`print`, `println`, `printf`, `html`, `js`, `urlquery`) also bounds its result by `max_output_bytes`. An oversized intermediate result can therefore fail even if a later pipeline stage would shorten it.
- VM builtins borrow their arguments. Before copying a `slice` or `index` result, the VM checks the selected data, including nested values. Text, keys and JSON number text together must fit `max_output_bytes` (`OutputTooLarge`). Collection entries together must fit `max_loop_iterations` (`IterationLimit`). These limits apply separately to each result, each bound range key, and each custom function's argument list and return value.
- Serialization and checked copies allow up to 128 nested containers, including across `Value.Json` boundaries. An `index` call accepts up to 128 keys. Exceeding either limit returns `RecursionLimit` and rolls back the render. These limits are independent of `max_call_depth`, which controls template calls. Infallible JavaScript escapers substitute `null` for an over-deep value.
- These are per-buffer limits. Total memory also includes input values, temporary values, existing buffer capacity, and any allocations made by custom functions. Cap input sizes separately when memory usage matters.
- Use trusted template source. Pass external data as ordinary values. Only construct a `Safe*` wrapper when the content is already safe for that specific context.
- Put a whole untrusted URL in one action (`href="{{.URL}}"`), or append actions after an established path, query, or trusted scheme. An action that could form part of a URL scheme is rejected at `seal()`.
- The analyzer rejects actions in `<meta content="…">` even for descriptions and social previews. The supported exception is a refresh URL with `http-equiv="refresh"` first and a literal `url=` prefix, as in `<meta http-equiv="refresh" content="0;url={{.URL}}">`.
- The internal benchmark AST walker (`ast_eval_tests.blood`) uses the same default output, iteration, and template call limits. Use `Sealed` for application rendering because the AST walker clones input values.

### Zero-Copy `std.json.Value` & Zero-Allocation `RenderScratch`

```blood
let sealed = html_template.compile("<ul>{{range .items}}<li>{{.name}}</li>{{end}}</ul>")?
let json_val = std.json.decode<std.json.Value>("{\"items\":[{\"name\":\"A & B\"}]}")?
let scratch = html_template.RenderScratch.new()
let out = std.bytes.Bytes.with_capacity(4096)

// The first render sizes the buffers. Clear the output before reusing it for a new page.
sealed.render_json_into_with_scratch("main", json_val, mut scratch, mut out)?
```

### Standalone Escapers (matches `anomalyco/blood#517`)

- `html_text`, `html_attr`, `html_attr_unquoted`
- `url_filter`, `url_query`, `is_safe_url`
- `js_text`, `js_value`
- `css_text`, `css_value`
- Buffer-reusing `*_into` variants (`escape_html_into`, `filter_url_into`, `escape_js_str_into`, `escape_css_str_into`, ...)

### Trusted Wrappers

Exact companion API parity with `http.SafeHtml` (`as_str`, `into_str`, `raw_trusted`) for easy upstream merge:
`SafeHtml`, `SafeAttr`, `SafeCss`, `SafeJs`, `SafeJsStr`, `SafeUrl`, `SafeSrcset`.

## Performance: A/B Races & Go `html/template` Comparison

Measured on Linux x86-64-v3 (AMD Ryzen 9 3900X), Blood `v0.0.20` (`blood bench --samples 30`, `-O3`) vs Go `1.27.5` (`go test -bench=. -benchmem -count=5`).

### Head-to-Head: 200-Row × 10-Column Context-Escaped SSR Table (~44 KB HTML + URLs + `<script>` JSON)

| Engine | Median Time | Throughput | Allocs / Render | Speedup vs Go |
|---|---:|---:|---:|---:|
| Go `1.27.5` `html/template` (`map[string]any`) | 2,289,116 ns | ~19 MB/s | 17,914 allocs (374 KB) | 1.0x |
| Go `1.27.5` `html/template` (typed `struct`) | 2,264,974 ns | ~19 MB/s | 15,707 allocs (337 KB) | 1.0x |
| Blood Race 1 Baseline: Flat Arena AST Walker (`Value`) | 733,802 ns | ~60 MB/s | — | 3.1x |
| Blood Race 4 Baseline: Bytecode VM without PIC (`Value`) | 74,363 ns | ~592 MB/s | 0 allocs | 30.5x |
| Blood Bytecode VM `render()` (`Value`, fresh `SafeHtml`) | 34,957 ns | ~1.26 GB/s | fresh output + scratch | 64.8x |
| **Blood Bytecode VM `render_into_with_scratch` (`Value`)** | **33,258 ns** | **~1.32 GB/s** | **0 allocs (0 B)** | **68.1x** |
| **Blood Bytecode VM `render_json_into_with_scratch` (`std.json.Value`)** | **31,168 ns** | **~1.41 GB/s** | **0 allocs (0 B)** | **72.7x** |

### Race 2: SIMD Escaper Showdown (1 KB Input)

| Workload | Scalar | `u8x16` SIMD | **Hybrid `u8x32` Bitmask-Drain + `SpareWriter`** | vs Scalar | vs `u8x16` |
|---|---:|---:|---:|---:|---:|
| HTML clean 1 KB | 587.0 ns | 65.28 ns | **36.60 ns (~28.0 GB/s)** | **16.0x** | **1.78x** |
| HTML dirty 1 KB | 1,636.6 ns | 1,252.4 ns | **563.5 ns** | **2.90x** | **2.22x** |
| JS string clean 1 KB | 900.8 ns | 93.08 ns | **37.03 ns (~27.7 GB/s)** | **24.3x** | **2.51x** |
| JS string dirty 1 KB | 2,382.8 ns | 1,837.3 ns | **917.4 ns** | **2.60x** | **2.00x** |

### Hill-Climbing Progression (200-Row × 10-Column SSR Table)

1. **Flat Arena AST Walker (Race 1 baseline):** `724.1 µs`
2. **Initial Bytecode VM (PathSlot + coalesced slab + fused `EmitField1Esc`):** `127.8 µs` (5.7x)
3. **Round 1 (Hybrid `u8x32` bitmask-drain + `SpareWriter` + fused `[UrlFilter, HtmlAttr]`):** Escapers 2x–3.4x faster
4. **Round 2 (`EmitLitField1Html` super-op + direct borrowed-row `range` loop + `@inline(never)` cold outlining):** `81.5 µs` (-36%)
5. **Round 3 (256-byte `URL_HTML_SAFE_LUT` + zero-CoW PIC miss outlining + sliced `body_code`):** `68.0 µs` (-17%)
6. **Rounds 4–5 (`@inline` hot HTML fast-path + `@inline(never)` cold arm + direct URL dispatch + security budgets):** `64.4 µs` (`Value`) / `63.2 µs` (`std.json.Value`)
7. **Round 6 (Chunked `SpareWriter` row windows + `EmitLitField1UrlAttr` + `buf.view_of()` + single-table AVX2 JS/URL escapers):** **`33.3 µs` (`Value`) / `31.2 µs` (`std.json.Value`)**

## Architecture & Upstream Integration Notes

The package is intentionally capability-free (`caps: []`) with zero third-party dependencies so it can drop cleanly into Blood's `pkg/` tree (e.g. `pkg/html_template/` or `pkg/http/template/`):

| File | Responsibility |
|---|---|
| `types.blood` | `Safe*` wrappers (matching `http.SafeHtml`), `ErrorKind`/`Error`, `Value`, `Func`, `EscStep`/`EscPipeline` |
| `output.blood` | Output and scratch buffer growth checks shared by both renderers |
| `escape.blood` | Standalone & `[u8]`-native AVX2 SIMD escapers (`find_stop_nibble` + `u8x32` bitmask drain + `SpareWriter`), fused URL+HTML escaper, 0-alloc multi-stage pipelines |
| `lex.blood` | Go `html/template` lexer (`{{ }}`, `{{- -}}`, `{{/* */}}`, raw/interpreted strings, escapes, `$vars`, spaced `.Field` tracking) |
| `ast.blood` | Flat arena-indexed AST (`ParsedArena`, zero `Box`) + recursive-descent parser (`if`/`else if`, `range`, `with`/`else with`, `define`, `template`, `block`, `break`, `continue`, pipelines) |
| `context.blood` | Compile-time HTML/JS/CSS/URL/RCDATA/Srcset/Meta-Refresh state machine, comment stripper, branch join lattice, and `(tmpl_id, entry_ctx)` specialization |
| `compile.blood` | Lowering to immutable `Sealed` bytecode (`lit_slab` coalescing, `EmitLitField1Html` fusion, lexical var slots, function binding, `est_bytes` pre-sizing) |
| `vm.blood` | Zero-clone `PathSlot` + direct borrowed-row VM, Monomorphic Row PIC, reusable `RenderScratch`, full Go builtin library |
| `builtin_args.blood` | Borrowed VM arguments and size checks before copying selected data |
| `html_template.blood` | Public facade (`Templates`, `Sealed`, `compile`, `render*`, standalone escapers) |
| `html_template_tests.blood` | Functional, Go `html/template` XSS corpus, error rollback, and `@budget(max_heap_allocs: 0)` tests |
| `budget_tests.blood` / `audit_probe_tests.blood` | Render limits, buffer capacity, and context analysis regressions |
| `package_contract_tests.blood` | External-package contract checks (manifest/namespace ownership, batch isolation, and offline `blood pkg add` + `blood check` + `blood test` in a `caps: []` consumer) |
| `bench_template_tests.blood` / `ast_eval_tests.blood` | 4-race `blood bench` A/B harness (kept in the test batch so external dependents skip benchmark-only code) |

## Verification

The benchmark suite includes template compilation (`bench_compile_table`), a title and row count (`bench_summary_200`), and full table rendering. Run the same benchmarks on both revisions and the same machine to compare local performance.

```sh
blood check --all-errors
blood lint
blood test
blood test --engine native
blood test html_template_tests.blood budget_tests.blood audit_probe_tests.blood --engine vm
blood bench --samples 30
```

## License

Licensed under the [MIT License](LICENSE).
