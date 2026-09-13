# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.1] - 2026-09-13

### Fixed

- Unknown attributes (no matching `@attr` field) no longer consume the next
  sibling element: `deserialize_ignored_any` used to discard the in-hand
  attribute value and then skip the following element as the "ignored value",
  silently dropping subtrees (e.g. `<rss version="2.0">` lost its
  `<channel>`). Attribute values are now dropped without touching the event
  stream.

## [2.0.0] - 2026-07-18

### Changed

- **Breaking:** Enum-typed struct fields now serialize as
  `<field><Variant>…</Variant></field>` instead of a bare variant element, and
  the deserializer expects that shape. The old shape did not round-trip.
  **Migration note:** externally-authored XML that uses the old bare variant
  shape must be updated to wrap the variant element in the field element.
- **Breaking:** `to_string_with_root` now applies the root name to top-level
  structs (previously the given root name was ignored).
- **Breaking:** `with_declaration()` now actually emits
  `<?xml version="1.0" encoding="UTF-8"?>` (it was previously a no-op).
- **Breaking:** Structs with no children or text content now self-close
  (`<Tag/>` instead of `<Tag></Tag>`).
- **Breaking:** Corrected an off-by-one in pretty-print indentation.
- Error `Display` strings now include `at line L, column C` on many errors that
  previously carried no position.
- `serde`'s `derive` feature is no longer forced on downstream consumers; the
  library depends only on serde's traits.
- Clarified documentation: namespace-prefixed names are passed through without
  resolution; `unsafe` usage wording corrected.

### Fixed

- Attribute fields declared after regular fields are no longer silently
  dropped.
- Non-string scalar map keys now serialize as element names instead of
  corrupting output. Note: keys must be valid XML names to produce strictly
  valid documents.
- `$text` renames now work on deserialization.
- Comments, processing instructions, and an XML declaration before the root
  element no longer break deserialization.
- Columns in error positions now count characters, not bytes.
- Positions are no longer corrupted by multi-line attribute values.
- DOCTYPE declarations containing quoted `>`/`<` now skip correctly.
- Text content interleaved with comments or processing instructions is now
  concatenated instead of truncated.

### Added

- Borrowed zero-copy deserialization: `&'de str` fields and `#[serde(borrow)]`
  attributes.
- `$text` alias for text content.
- Line, column, and offset information on all reader and value-parse errors.
- Documented whitespace-trimming behavior.

### Removed

- **Breaking:** Unused public items `escape::escape_attr`,
  `escape::unescape_to`, and `writer::StringXmlWriter`.

### Performance

- memchr-accelerated escaping.
- Allocation-free element-name stacks in both the reader and the serializer.
- Streaming struct serialization (no per-subtree buffering).
- Lazy line/column tracking.
- Removed per-scalar and per-attribute allocations.
- Roughly 50% smaller `Result` on the event loop via a boxed error kind.

## [1.0.0]

- Initial release.
