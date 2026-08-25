# Changelog

All notable changes to `serde_axon` are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this crate follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0]

Duplicate detection no longer degrades quadratically, and `Value` gains the
map lookup it never had. A minor release: the additions are additive and no
existing behaviour changes.

### Fixed

- **Duplicate detection was quadratic in four places** — `put_pair` while
  parsing a map, `dedup_set` while parsing a set, and `validate_write` for both
  map keys and brace-node attribute names. Each rescanned everything that came
  before, so a body of n distinct entries cost n(n-1)/2 comparisons.

  This is a resource-exhaustion hole rather than only a slow path. Section 16's
  `max_container` bounds the entry count, not the work spent per entry, so a
  document the parser accepts as conforming could occupy it indefinitely. A
  32,000-key map took 1,805 ms to parse; the default limit of 1,048,576 entries
  extrapolates to roughly 1,900 seconds. Strict duplicate rejection and
  mandatory resource limits are both advertised safety properties, and the
  duplicate check was the part that did not hold.

  Small bodies keep the pairwise scan, which beats any index and is where
  ordinary records live. Larger ones build an index once: a key-to-position map
  while parsing, a name set while validating, and for sets a grouping key that
  equal elements are guaranteed to share. Elements the key cannot describe —
  anything holding a NaN, which equals nothing including itself, and compound
  values whose keys would have to mirror structural equality exactly — stay on
  the pairwise path, which is sound because such a value can never equal one
  that was grouped.

  Measured on one machine: a 4,000-key map parses in 2.15 ms against 17.2 ms
  and writes in 0.61 ms against 14.97 ms; at 32,000 keys parsing is 19.6 ms
  against 1,805 ms. Both paths now scale at about 2.1x per doubling instead of
  4-5x. Ordinary records do not regress — 1,000 five-field records serialise in
  0.532 ms against 0.573 ms — because small bodies never allocate an index.

  Insertion order, the `last_wins` replacement position, which duplicate is
  reported, and error offsets are all unchanged.

### Added

- **`Value::get`, `Value::entries` and `Value::position_of`.** `Value` had no
  lookup at all, so every caller wrote its own scan. These give one shared
  implementation with the right key semantics. Both lookups are linear, and say
  so: map bodies are pair vectors with no index, so a loop of lookups over one
  wide map is still quadratic overall. Callers doing many lookups against the
  same map should walk `entries` once and build their own index.

## [1.1.1] — 2026-08-23

A documentation and test release. No behaviour changed: the public API is
unchanged, and every difference under `src/` is comment prose, so the compiled
library is equivalent to 1.1.0. It exists because the packaged crate carries
`tests/` and its own documentation, both needed to change, and crates.io
versions are immutable -- so shipping them means a version.

- **The differential suite now says what it actually asserts.** Its
  documentation claimed it compared the accept/reject decision, the canonical
  bytes, and the error *category*. It also compares the error *message*, and
  always had. That is deliberately stricter than AXON 2026 SPEC 17.1, which
  makes category ids API and explicitly does not extend that to message text:
  no caller may depend on the wording, but the two implementations must still
  produce one diagnostic for one input, and this is the assertion that keeps
  that true. Changing a message is therefore a coordinated change across both
  implementations plus a regenerated fixture.

- **`gen_schema.py` no longer records the interpreter's own spelling of an
  exception type.** CPython 3.13 renamed `re.error` to `re.PatternError`, and
  the generator wrote `type(exc).__name__` into the fixture, so `schema.json`
  regenerated identically only on 3.13 and later. The name is informational --
  this crate's suite reads `error_kind`, which was already stable -- so
  recording the canonical name leaves the checked-in bytes untouched while
  letting 3.11 and 3.12 reproduce them too.

- **Comment prose is Canadian/British, source code is American.** The split is
  now applied consistently: identifiers, string literals, error messages, and
  profile ids keep American spelling, while comments and documentation do not.
  Serde trait names, the `draft-ietf-cbor-serialization` identifier, and the
  RFC 8785 title are code and keep their own spelling. No compiled behaviour is
  affected.

- **AXON Schema `any_of` is specified.** The keyword shipped in 1.1.0 and was
  defined nowhere: SPEC section 18 now carries its shape and its alternation
  semantics, matching what this crate already implemented.

The Python reference is released separately as axonnext 1.0.1, which fixes
three places where it diverged from this crate: a missing schema `any_of`,
twelve diagnostics that omitted their schema path, and temporal messages
inherited from the host interpreter. Every one of those moved axonnext toward
the behaviour this crate already had, so 1.1.0 and 1.1.1 are equally in parity
with it.

## [1.1.0] — 2026-08-21

A minor release: it adds one public type, and everything else is a fix. The
fixes accumulated after 1.0.0 was published and had never been released, so this
is the first version to carry any of them.

### Added

- **`RawValue`** — arbitrary AXON carried through a typed structure without
  being interpreted.

  Serde's data model is narrower than AXON's. Crossing into it turns a decimal
  and a temporal into strings, a tuple and a set into sequences, and an ordered
  map and a tagged node into plain maps, which is why `Value` deliberately
  implements neither `Serialize` nor `Deserialize`. The cost of that decision
  fell on anyone needing a field of unknown shape inside an otherwise typed
  structure — an open extension point, a passthrough field, a format that must
  preserve what it does not recognise. Such a field previously forced the whole
  document to be handled untyped.

  `RawValue` holds the AXON source text of one value and returns it untouched:

  ```rust
  #[derive(Serialize, Deserialize)]
  struct Record {
      name: String,
      extra: RawValue,   // any AXON at all, kept exactly as written
  }
  ```

  Owned rather than borrowed. The `serde_json` equivalent is unsized so it can
  borrow from the input buffer, which needs a transparent-newtype cast through
  `unsafe`; this crate is `#![forbid(unsafe_code)]`, and borrowing would buy
  nothing because a value is always rendered from the parsed tree rather than
  sliced out of the source.

  The text is produced by this crate's own writer and read back by its own
  parser, so nothing crosses Serde's data model on the way through and the
  canonical bytes are unchanged. A `RawValue` cannot alter how a document
  compares against the reference implementation.

### Fixed

- **Writing a decimal with an extreme exponent could panic or exhaust memory.**

  A decimal is `mantissa * 10^exponent` and positional notation writes every
  place, so the exponent alone decides the output size. `write_decimal_digits`
  negated the exponent to obtain the scale, and `i32::MIN` has no negation:
  `1E-2147483648D` panicked in a debug build and, in release, wrapped back to
  `i32::MIN`, which `as usize` sign-extended into roughly eighteen quintillion —
  the number of zeroes the padding loop then attempted. In the other direction
  nothing overflowed at all: `1E2147483647D` is fourteen bytes of input asking
  for two gibibytes of output, an amplification of about 150,000,000 to one.

  The negation is now `unsigned_abs`, matching the fix `write_offset` has
  carried since audit M7 and the `checked_add` guard `decimal_numeric_parts` has
  carried since audit M10 — this site sits between them and was missed by both.
  A new writer limit refuses a decimal whose positional form would exceed one
  million digits, enforced in `validate_write` before anything is allocated,
  alongside the existing depth limit. Parsing is unchanged, so the accept/reject
  boundary against the Python reference has not moved.

- **`^..Z[Europe/London]` could not be represented and was rejected.** AXON §6.6
  keeps `Z` distinct from `+00:00`, and that distinction survives into a named
  zone, so `Zone::Named` now records which spelling was used.

- **Decimal zero took different CIDs depending on its scale.** `0D`, `0.0D` and
  `0.000D` are one value and must have one canonical spelling; the trailing-zero
  loop stopped while one digit remained, so a mantissa of `0` with a negative
  exponent kept its scale.

- **Signed decimal zero made the text↔binary round trip lossy.** AXON §5.2 has
  no signed integer zero, and Binary AXON encodes a decimal mantissa as a CBOR
  integer, where `-0D` and `0D` share the bytes `c4820000`.

- **Migration rewrote reserved barewords to `null`, silently changing values.**
  The tokenizer classifies `true`, `false` and `null` as name tokens, so the
  pending-legacy-name rule turned `true []` into `null []`. The quoted spelling
  `'true'` is a name and is deliberately unaffected.

- **Migration fused a bareword into its neighbour, losing data.** Only `(` and
  `[` were spaced, so `'quoted name'1_0[1 2]` became `null1_0[1 2]` and the
  `1_0` was lost from the migrated document.

- **Two parser diagnostics were wrong.** `3.5:` and `1d:` reported a stray token
  rather than the bare-temporal tripwire the constraint index requires, and
  `1d[]` reported `unsupported-profile-feature` because a speculative parse
  raised instead of yielding to the number path.

- **Schema `any_of` could be driven exponentially.** Alternatives are explored
  independently, so nested alternation costs 2^d evaluations for a value
  matching none of them. The cost now has its own budget, mirroring
  `MAX_ANY_OF_EVALUATIONS` in the Python reference.

- **Resolving a CST span was quadratic in document size.** Byte offsets are now
  resolved through a line-offset table built in one pass.

## [1.0.0] — 2026-07-28

First release.
