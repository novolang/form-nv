# Changelog

All notable changes to form-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.3 — 2026-11-29

### Changed

- `formscan.hex_value`, `formscan.hex_digit` and `formscan.byte_safe` are thin wrappers over `ascii.hex_value`, `ascii.hex_digit` and `ascii.is_alnum`, and `formfield` and `formpart` test digits and letters with `ascii.is_digit` and `ascii.is_alnum`.  No signature and no answer changes.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.2 — 2026-11-02

The manifest names the modules that are host-only (`host_modules`), so the audit's firmware probe, which claims `formscan` alone, builds for the microcontroller.  No signature and no behaviour changed.

This release requires novo 0.23.0 or later.

## 0.1.1 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  No signature and no behaviour changed.

## 0.1.0 — 2026-09-27

The first implementation of the interface published as 0.0.1: the
WHATWG urlencoded parser and serialiser, the multipart reader with its
limits, typed field reads and the refusals.

### Added

- `formscan.scan_out_count` and `scan_out_at` answer every decoded byte
  of a step.  A `%` that turns out to begin no escape is written out
  with the digit after it and the byte that showed it, so one step can
  decode up to three bytes.  `scan_out` is the first of them.
- `FormStep.data` and `FormDrained.data` are the bytes an event's
  ranges index.
- `tests/formerr_tests.nv`, and `tests/differential_tests.nv`, which
  checks the urlencoded parser and serialiser against Python's
  `urllib.parse` and the multipart reader against its `email` package,
  written by `tools/differential.py`.
- `tests/alloc_scan.sh` checks the emitted LLVM for an allocation in
  `formscan`, with a negative control that must be caught.

### Changed

These break code written against 0.0.x.

- A `FormBodyChunk` range and a `FormHeaderField` range index the
  step's `data`, not the chunk fed.  The two are the same buffer unless
  the reader held back the end of the previous chunk, which it does
  when that end could be the start of a delimiter, and in a header
  section that has not ended.  `pending_bytes` is at most the
  boundary's length plus three in a part's body, and at most
  `max_headers_bytes` in a header section.
- `FormReader`'s fields describe the reader and changed with it.
- `formurl.serialise_into` takes its buffer as `var out: Bytes`, since
  it writes into it.
- `formscan.scan_fields` and `scan_field_done` count non-empty fields
  only, as `formurl.parse` does.
- `formpart.boundary_of` refuses a boundary outside RFC 2046's
  `bchars`, such as one holding `;`.
- `formpart.filename_is_safe` refuses a `\` as well as a `/`.

### Toolchain

- The toolchain floor is 0.14.0, and mime-nv is `^0.1.0`.  The bodies
  target novo 0.14.0 and carry no workaround for a compiler defect.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `formscan` — `FormScan` as four integers of `@value` state, decoding
  as part of the walk, and the byte arithmetic a device sizing its own
  buffer uses.
- `formurl` — `FormPair` as spans, `parse` that cannot fail because the
  standard has no error case, `parse_bounded` that can, the ordered
  lookup, and the WHATWG serialiser.
- `formpart` — `FormEvent`, the feed-and-drain reader, `FormLimits`
  with six bounds, `boundary_of` and `boundary_of_type`, and `collect`
  with no unbounded variant.
- `formfield` — `get_int` / `get_bool` / `get_list` and their
  neighbours, `checkbox` as the one call where absence means false, and
  `check` over a list of expectations.
- `formerr` — twenty-one refusals, `error_field`, and `status_for`.

### Known

- **`FormEvent` is the load-bearing interface**, and the argument is a
  security one: a body chunk is a RANGE into the chunk the caller just
  fed, so an upload endpoint's memory is never the client's decision.
  `pending_bytes` is published so a test can assert it.
- **The limits refuse rather than grow**, each at the byte the bound
  was crossed, and `collect` has no variant without them.
- **Every field refusal names the field**, and `check` answers all of
  them; `status_for` publishes the status mapping because two handlers
  making it separately will disagree.
- **A boolean's spellings are the web's**, and `checkbox` is the one
  call where an absent field means false.
- **The device claim is BUILT** and covers `formscan` alone —
  `tests/embedded_probe.nv` links for `--target=nrf52-qemu` and says in
  its own header which half is not claimed.
- **One dependency, mime-nv**, for the boundary out of a parsed
  `Content-Type`; url-nv is absent, and the README's table lists the
  four places the WHATWG parser and urllib's disagree.
- **No effect-polymorphic signature**, unlike this lane's other three:
  this package writes nothing, and the README says so rather than
  leaving the absence to be noticed.
- The scaffold's `src/form.nv` was dropped for five prefixed modules.

### Design notes

No signature in this package is effect-polymorphic, unlike its
siblings, because the package writes nothing: the urlencoded serialiser
answers a string or fills the caller's buffer, and the multipart half
is a reader. A handler streaming a part to a sink passes its own
`Write` implementation to its own function.

The named first consumer is `compiler/stdlib/http_server.nv`, which has
both halves by hand: `http_server_query_get` walks `&`-separated fields
with `str.split` and answers only the first match, so a repeated key
loses every value but one, and `http_server_url_decode` is a 25-line
percent-decoder beside it. `formurl.get_all`, `formurl.decode` and
`formscan.hex_value` replace them. The standard library has no
multipart support at all.

The scaffold's `src/form.nv` was dropped for five prefixed modules.
