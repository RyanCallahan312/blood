# shape

Early pre-alpha OpenType text shaping in pure Blood: zero FFI, zero `unsafe`, depending only on
`std` and `pkg/font`. Outputs exact font design units with UTF-8 byte-offset clusters, fails closed
whenever an active unsupported OpenType or AAT feature could affect a run, and leaves the output
`Buffer` untouched on every error. Warmed `Engine.shape_into` runs with zero heap allocations,
verified with `@budget(max_heap_allocs: 0)` in `shape_tests.blood`.

## Usage

Direct shaping with `Engine` (call `engine.clear()` before switching `font.Store` instances):

```blood
let store = font.Store.new()
let face_id = store.insert(move font_bytes)?
let .Some(face) = store.face(face_id) else { return }
let engine = shape.Engine.new()
let out = shape.Buffer.new()
let text: [u8] = "AVATAR"
let request = shape.Request {
    face: face_id,
    text,
    start: 0,
    end: text.len().to_u32(),
    coordinates: [],
    features: [],
}
engine.shape_into(face, request, mut out)?
```

Disabling unsupported default-on `GSUB` features explicitly (later entries for the same tag win):

```blood
let features: [shape.Feature; 3] = [
    shape.Feature { tag: font.Tag.from_bytes([0x6C, 0x69, 0x67, 0x61]), value: 0 }, // liga
    shape.Feature { tag: font.Tag.from_bytes([0x63, 0x61, 0x6C, 0x74]), value: 0 }, // calt
    shape.Feature { tag: font.Tag.from_bytes([0x63, 0x63, 0x6D, 0x70]), value: 0 }, // ccmp
]
let request = shape.Request {
    face: face_id,
    text,
    start: 0,
    end: text.len().to_u32(),
    coordinates: [],
    features: features[0..3],
}
engine.shape_into(face, request, mut out)?
```

Shaping through the `Shaper` service with `Shaper.Pure` or the deterministic monospace test layer
`Shaper.Fixed`:

```blood
provide { shape.Shaper.Pure(move store) } {
    let metrics = shape.Shaper.metrics(face_id, [])?
    shape.Shaper.shape_into(request, mut out)?
}

provide { shape.Shaper.Fixed(600, 1000) } {
    shape.Shaper.shape_into(request, mut out)?
}
```

## Current scope

- **Scripts and direction:** left-to-right `Latin` (`Latn`), `Common` (`Zyyy`), and `Inherited`
  (`Zinh`). `Script.Tag` spellings of those three ISO 15924 tags are normalized automatically;
  `Zzzz` and all other tags (including lowercase `latn`) fail closed.
- **OpenType layout selection:** `GSUB` and `GPOS` versions 1.0 and 1.1 (non-zero
  `featureVariationsOffset` fails closed with `UnsupportedVariation`), `ScriptList` lookup (`latn`,
  `DFLT`, `dflt` for `Latin`; `DFLT`, `dflt`, `latn` for `Common` and `Inherited`), `LangSys`
  selection with `defaultLangSys` fallback, `requiredFeatureIndex` (separate and cannot be
  disabled), first-record-wins deduplication per tag in `LangSys.featureIndices`, one shared set of
  18 default-on horizontal LTR features across both `GSUB` and `GPOS`, `Extension` unwrapping
  (`GSUB` type 7, `GPOS` type 9), and ascending deduplicated `LookupList` execution.
- **Positioning:** `GPOS` `PairPos` formats 1 and 2 (`Coverage` and `ClassDef` formats 1 and 2,
  with contiguous format-2 `startCoverageIndex`, matching `pairSetCount`, and strictly ascending
  `PairSet` `secondGlyph` validation; signed `xPlacement`, `yPlacement`, and `xAdvance`
  `ValueRecord` fields, while `yAdvance` is consumed for stride and ignored in horizontal layout;
  zero Device offsets; and first-subtable-wins). `Glyph.Flag.UnsafeToBreak` is set on the second
  glyph for any non-zero horizontal adjustment; when `valueFormat2 != 0` skips the second glyph, it
  is always set on the second glyph and (if present) the following third glyph, even when both
  `ValueRecord`s are all zeros. Legacy `kern` runs via `font.Face.kern_advance` when `kern` is
  enabled and the selected `GPOS` `LangSys` has no `kern` feature; if `GDEF` provides a
  `GlyphClassDef`, any class-3 mark glyph in the run fails closed with `UnsupportedFeature(kern)`,
  while without `GDEF` legacy `kern` does not synthesize Unicode mark classes (consistent with
  precomposed-only input).
- **Fail-closed gating:** active `GSUB` lookups and non-`PairPos` `GPOS` lookups check each
  subtable's required primary `Coverage` against the run's glyphs, so unrelated runs (such as plain
  Latin under `mark`/`mkmk`) still succeed. `PairPos` `lookupFlag` ignore and mark-filtering bits
  consult `GDEF` `GlyphClassDef` (failing closed when `GDEF` lacks one or when any glyph in the run
  has an ignored class). `U+2044` fails closed when `frac`, `numr`, or `dnom` is present in
  `LangSys` and not disabled. On non-empty runs, AAT `morx` and `mort` (regardless of `GSUB`
  presence), `kerx` (when `kern` is enabled unless both `GSUB` has at least one lookup and the
  selected `GPOS` `LangSys` has a `kern` feature), and `trak` (when `size_points > 0` and not
  disabled) fail closed.
- **Printable-ASCII fast path:** eligible cached plans lazily build a flat table for `0x20..=0x7E`
  that produces identical glyph output and flags to the general path when both paths succeed,
  allocating the `95 x 95` `i16` kern matrix only when at least one ASCII pair is non-zero.

## Non-goals

- No Unicode NFC/NFD normalization; input is mapped directly via `font.Face.glyph_id`.
- No bidirectional reordering, right-to-left shaping, or vertical shaping.
- No default-ignorable or control-character glyph synthesis, and no complex-script shapers.
- No `GSUB` substitution execution, `GPOS` mark/cursive/contextual positioning, or non-zero Device
  table adjustments.
- No variable-font instancing (non-empty `coordinates` fail closed via
  `font.Face.with_coordinates`, and non-zero v1.1 `featureVariationsOffset` fails closed with
  `font.Error.Kind.UnsupportedVariation`).

## Errors and limits

| Error variant | When returned |
|---|---|
| `UnknownFace(FaceId)` | `Shaper.Pure` has no registered face for the ID |
| `InvalidUtf8 { at }` | Invalid UTF-8 in `start..end`, or `start`/`end` on a continuation byte |
| `InvalidRange { start, end, len }` | `start > end` or `end > text.len()` |
| `InvalidSize` | Non-finite or negative `size_points`, or invalid `Shaper.Fixed` metrics |
| `UnsupportedScript(Script)` | Normalized script is not `Latin`, `Common`, or `Inherited` |
| `UnsupportedDirection(Direction)` | Direction is `RightToLeft` or `TopToBottom` |
| `UnsupportedFeature(Tag)` | Active unsupported `GSUB`/`GPOS` lookup, flag, Device, or AAT table |
| `LimitExceeded` | Any cap below, `text.len() > u32.MAX`, work budget, or `i32` overflow |
| `Font(font.Error)` | Malformed layout table (`at` is table-relative) or unsupported variation |

| Constant | Value | Meaning |
|---|---|---|
| `MAX_GLYPHS` | `1_048_576` | Maximum glyphs emitted per `shape_into` call |
| `MAX_FEATURES` | `256` | Maximum entries in `Request.features` |
| `MAX_LOOKUPS` | `4_096` | Maximum unique active lookups inspected per plan |
| `MAX_SUBTABLES` | `4_096` | Maximum lookup subtables inspected per plan |

Internal traversal caps also bound `ScriptList` (`1_024`), `LangSys` (`4_096`), `FeatureList`
(`4_096`), `LangSys` feature indices (`4_096`), raw feature-to-lookup references (`16_384`), and
per-plan/per-run work (`16_777_216` steps). Because `MAX_SHAPE_WORK` counts actual general-path
probes, a huge printable-ASCII run with many disjoint non-ASCII guards can succeed on the flat
`AsciiTable` path while hitting `LimitExceeded` on the general path. Each `Engine` also retains up
to 64 LRU-cached plans, evicting the least recently used entry instead of returning `LimitExceeded`.
