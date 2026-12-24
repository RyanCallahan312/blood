# typeset

Early pre-alpha paragraph layout and virtualized galley in pure Blood: zero FFI, zero `unsafe`,
depending only on `std`, `pkg/font`, and `pkg/shape`. Coordinates use exact signed `1/256`-point
`Unit` values (`i64`), design-unit scaling uses exact 128-bit arithmetic rounded half away from
zero, and every failing `shape_into`, `layout_into`, or `Galley.set_layout` call leaves its output
untouched. Warmed `break_into`, `Layout` queries, and `Galley` queries run with zero heap
allocations, verified with `@budget(max_heap_allocs: 0)` in `typeset_tests.blood`.

## Usage

Shape once into a width-independent `ShapedParagraph`, then break or lay out into a reusable
`Layout`:

```blood
let .Some(face_id) = font.FaceId.from_u32(0) else { return }
let .Some(style_id) = typeset.StyleId.from_u32(0) else { return }
let text: [u8] = "Hello, Blood typesetting."
let styles: [typeset.Style; 1] = [typeset.Style { face: face_id, size: typeset.Unit.points(14) }]
let spans: [typeset.Span; 1] = [
    typeset.Span { start: 0, end: text.len().to_u32(), style: style_id },
]
let input = typeset.Input {
    text,
    styles: styles[0..1],
    spans: spans[0..1],
    inline_boxes: [],
    features: [],
    coordinates: [],
}
let scratch = typeset.Scratch.new()
let shaped = typeset.ShapedParagraph.new()
let layout = typeset.Layout.new()
let options = typeset.Layout.Options { max_width: typeset.Unit.points(120) }

provide { shape.Shaper.Fixed(600, 1000) } {
    typeset.shape_into(input, mut scratch, mut shaped)?
    typeset.layout_into(shaped, options, [], mut scratch, mut layout)?
}
```

Use `break_into` directly when you want a pure (`needs {}`) re-break on resize; if it returns
`Layout.Status.NeedsReshape`, call `layout_into` with `shape.Shaper` to reshape and refit only the
runs split at `shape.Glyph.Flag.UnsafeToBreak`.

For long documents, build a `Galley` and fill visible paragraphs in any order while preserving
scroll position (the host owns scheduling; `Galley` does not use `std.tasks`):

```blood
let estimate = typeset.Galley.Estimate {
    line_height: typeset.Unit.points(18),
    bytes_per_line: 80,
    paragraph_gap: typeset.Unit.points(6),
}
let galley = typeset.Galley.from_text_lines(document_bytes, estimate)?
let visible = galley.visible_range(scroll_y, viewport_height)
let pending: Vec<typeset.ParagraphId> = Vec.new()
galley.unmeasured_into(visible, mut pending)
let anchor = galley.anchor_at(scroll_y)
let delta = galley.set_layout(paragraph_id, move paragraph_layout, anchor)?
scroll_y = scroll_y.saturating_add(delta)
```

## Coordinate and layout conventions

- **Units and axes:** `Unit` is signed `1/256` logical point (`Unit.PER_POINT == 256`). Paragraph
  and galley coordinates start at `(0, 0)` with `x` positive right and `y` positive down.
  `Style.baseline_shift` is positive upward (superscripts), so
  `Layout.Glyph.y = line.baseline - baseline_shift - scaled_y_offset`.
- **Line metrics:** `ascent` and `descent` are both `>= 0` (`descent` extends downward below
  `baseline`). `line.baseline` is relative to the paragraph top. Leading (`line_gap`, or
  `line_height - (ascent + descent)` when `Style.line_height` is `.Some`) is split evenly above and
  below. When `Style.line_height` is smaller than `ascent + descent`, `line.height` equals that
  non-negative override with half-leading centered on `baseline`, so `line.y` stays monotonic.
- **Line width and whitespace:** `line.width` is the visible advance excluding trailing collapsible
  whitespace (`' '` and `'\t'`), which hangs outside line-fit and alignment width while remaining in
  `line.start..line.end` and in glyphs/clusters for `caret_rect` and `hit_test`. `U+200B` clusters
  receive zero advance and no `letter_spacing`. `'\t'` uses its shaped advance without tab stops.
  `Layout.width` is the maximum `line.width` across all lines (`Unit.ZERO` when empty).
- **Spacing and inline padding:** `letter_spacing` is added to each shaped cluster (except
  `U+200B`); `word_spacing` is added to `' '` and `U+00A0`. `inline_padding` is inserted once before
  a span's first content atom and once after its last, never duplicated across an internal soft
  wrap.
- **Hard breaks and inline boxes:** `\r\n` (one 2-byte break, even across a span boundary), `\n`,
  `\r`, `U+2028`, and `U+2029` end lines and are never passed to `shape.Shaper`. A trailing hard
  break adds a trailing empty line (`is_hard_break: false`) so `caret_rect` at `text.len()` lands on
  the new line. Empty `text` with non-empty `styles` produces one empty line using `styles[0]`;
  empty `text` with empty `styles` produces zero lines. Each `InlineBox` anchors at a 3-byte UTF-8
  `U+FFFC` (`0xEF 0xBF 0xBC`) that is not passed to `shape.Shaper`. A span splitting `U+FFFC` is
  rejected during span validation with `Error.InvalidUtf8` at the continuation byte.
- **Soft breaks and policies:** breaks are allowed after `' '`, `'\t'`, `U+200B`, and `'-'`, and
  before/after `InlineBox` (never immediately before `' '` or `'\t'`, never immediately adjacent to
  `U+00A0`, and never inside a `Keep.Together` span). Emergency breaks split at the last fitting
  grapheme-aligned cluster and always emit at least one cluster or box per line. `Balanced` runs
  `Greedy` per hard-break segment and binary-searches the smallest target width `<= max_width` (at
  most 63 steps, zero heap allocations) keeping the same line count, then aligns against the
  original `max_width` and `bands`. `NoWrap` breaks only at hard breaks.
- **Truncation and overflow:** `max_lines: .Some(0)` produces literally zero lines.
  `Layout.is_truncated` is `true` when `max_lines` drops at least one line or when any emitted
  line's visible `width` exceeds its band's available width
  `max(0, max_width - indent_start - indent_end)`. `Layout.overflow` returns the configured
  `Overflow`, clamping negative `FadeEnd` widths to `Unit.ZERO`.
- **Reshape and refit:** `layout_into` splits and reshapes only runs containing active
  `UnsafeToBreak` line-break offsets, remembers line-start/break pairs that shrank after reshaping,
  and drops moved splits so original kerning is restored. It runs at most `MAX_RESHAPE_PASSES`
  passes and guarantees `out.status() == .Complete` on success.
- **Galley:** stores a 16-byte entry per paragraph with a 4-byte `Option<std.NonMaxU32>` slot into
  a dense `Vec<Layout>` (zero `Layout` allocations for unmeasured paragraphs) plus a 1-based Fenwick
  tree built in `O(N)`. Each `set_layout` updates the running-mean line height in `O(1)`, updates
  the tree in `O(log N)`, and returns `new_anchor_y - old_anchor_y` to eliminate scroll jumps.

## Non-goals

- No full Unicode line breaking (UAX #14) or hyphenation dictionary.
- No bidirectional reordering (UAX #9), right-to-left layout, or vertical writing modes.
- No tab-stop calculation, justification, ellipsis glyph insertion, or font fallback.
- No internal task scheduling in `Galley`; callers drive shaping and layout on their own executor.

## Errors and limits

| Error variant | When returned |
|---|---|
| `InvalidUtf8 { at }` | Invalid UTF-8 byte, or a span boundary on a continuation byte |
| `InvalidRange { start, end, len }` | `start > end` or `end > len` for a span or style range |
| `InvalidSpan` | Empty, unsorted, overlapping, gapped, or incomplete spans |
| `UnknownStyle(StyleId)` | Span references a style index `>= Input.styles.len()` |
| `InvalidSize` | Non-positive size, negative metric/box/estimate, or zero `bytes_per_line` |
| `InvalidInlineBox { at }` | Non-ascending `at`, not pointing to `U+FFFC`, or outside one span |
| `UnknownParagraph(ParagraphId)` | `id` or `anchor.paragraph` is `>= galley.len()` |
| `IncompleteLayout` | `Galley.set_layout` received a `.NeedsReshape` layout |
| `LimitExceeded` | Any cap below, `i64` scaling/height overflow, or non-convergent reshape |
| `Shape(shape.Error)` | Failure returned by `shape.Shaper` |

| Constant | Value | Meaning |
|---|---|---|
| `MAX_TEXT_BYTES` | `16_777_216` | Max UTF-8 bytes in `shape_into` and `Galley.from_text_lines` |
| `MAX_STYLES` | `65_536` | Maximum entries in `Input.styles` |
| `MAX_SPANS` | `1_048_576` | Maximum entries in `Input.spans` |
| `MAX_INLINE_BOXES` | `65_536` | Maximum entries in `Input.inline_boxes` |
| `MAX_RESHAPE_PASSES` | `8` | Maximum reshape-and-refit passes in `layout_into` |
| `MAX_PARAGRAPHS` | `1_048_576` | Maximum paragraphs in `Galley.from_text_lines` |
