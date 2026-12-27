# PushbackCursorReceipt

[配布ZIPをダウンロード](./PushbackCursorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline compatibility workbench for refactoring Java byte-oriented lookahead routines. It compares a bounded original call sequence against allowed alternatives, preserves explicitly selected observations, and emits a replayable receipt with the minimum permitted edits.

A typical lookahead routine consumes a delimiter, pushes it back, and expects the next parser stage to see it. Replacing separate unread calls with an array unread, changing capacity, skipping instead of reading, or replacing a partial read with an exact-length operation can change visible results even if both versions eventually reach EOF. A successful call return is not the only thing worth preserving: the next byte, full remaining sequence, pending pushback, underlying source consumption, destination-array fringes, and errors all matter.

## Scope and prerequisites

- Linux, OpenJDK **21.0.13.1**, Python 3.12 tested; Python standard library and installed Java only; no dependency downloads.
- Only exact `PushbackInputStream` over a fresh `ByteArrayInputStream` containing short **synthetic** hex fixtures. No paths, real files, real streams, sockets, blocking I/O, shell/eval, Java source input, subclasses, reflection, concurrency or external data. Never put real or confidential bytes into examples or receipts.
- The fixture list can compare capacities 1–8, fixed source sequences 0–32 bytes, and ordering. Max 12 calls, 4 fixture IDs, each with 1–5 independent streams, 60 observations; allowed choices 1–5 per site and evaluation cap 1–10,000. Lowercase hex; even number of digits; empty hex is valid. Integer fields reject booleans.
- `available` equals the exact remaining bytes **only in this deliberately bounded memory-stream profile**. Do not extrapolate to general InputStream or allocate buffers from its estimates. Closed remaining is null, not an EOF-equivalent empty byte string.
- This is a test/repair planner for listed choices, not a source-code patcher, whole-program equivalence proof, parser generator or general stream emulator. Only chosen observations and fixtures are guaranteed by a matching receipt.

## Run

```sh
python3 -B pushback_cursor.py plan examples/01-read-unread-lookahead.json --out receipt.json --export replay-out
python3 -B pushback_cursor.py check examples/01-read-unread-lookahead.json receipt.json
python3 -B replay-out/replay.py replay-out/recipe.json --out-dir replay-check
```

Use **new** receipt and output names. Exit 0 for match/repair/check, 2 for invalid input, failed verification or I/O, 3 for HOLD. A HOLD has no selected replay export. Expected ordinary API exceptions are evidence and can be intentionally preserved; they are distinct from a probe/runtime/model failure. The checker recomputes the complete receipt, including runtime, SHA-256 of canonical contract JSON, choice vector, and every selected observation. On runtime/model discrepancy or unsupported runtime the planner reports `hold_native`. A cap before a full feasible depth gives `hold_cap`; exhaustion without a solution gives `hold_infeasible`. No speculative repair export.

## Contract

```json
{
  "version": 1,
  "steps": [
    {"old": {"op":"unread","arg":17},
     "choices":[{"op":"unread","arg":34},{"op":"unread","arg":17}]},
    {"old": {"op":"read","arg":null},
     "choices":[{"op":"read","arg":null}]}
  ],
  "fixtures":{"Main":{"streams":[{"capacity":2,"data":"aabb"},{"capacity":1,"data":""}]}},
  "views":[
    {"id":"delim","fixture":"Main","stage":2,"metric":"results","target":"old"},
    {"id":"left","fixture":"Main","stage":1,"metric":"remaining","target":"old"}
  ]
}
```

Each site's first choice is the candidate baseline; old calls need not be among the choices. Stage zero precedes all calls. View targets:
- `old`: hard equality to original trace.
- `candidate`: hard equality to baseline candidate trace.
- `soft`: track change from baseline; at least one hard view required.

Search order: minimize number of sites changed from choice 0; among all feasible choices at that depth, minimize the number of all named observations changed from the baseline; break ties lexicographically by the vector of zero-based choice indices. All fixtures and every evaluated stage are checked against the independent runtime probe. A mismatch at a later same-depth candidate also results in HOLD rather than claiming optimality.

### Operation allowlist

| op | arg | native action / evidence |
|---|---|---|
| noop | null | no operation |
| read | null | read one unsigned byte (0–255), or -1 |
| read_whole | hex or null | read into a fresh supplied sentinel byte array |
| read_slice | [hex or null, offset, length] | same, with bounded slice; returns count or -1 and full resulting array |
| read_n | -16..64 | readNBytes(n), hex actually returned |
| read_all | null | readAllBytes(), hex actually returned |
| unread | signed int32 | unread(int), low eight bits |
| unread_whole | hex or null | unread(byte[]), array order retained |
| unread_slice | [hex or null, offset, length] | unread(byte[],off,len); length **0..48** |
| skip | -16..64 | skip(long), actual consumption count |
| skip_exact | -16..64 | skipNBytes(long), void or exception; may consume before EOFException |
| avail | null | available() |
| mark | -16..64 | mark(int), no-op here |
| reset | null | reset(), unsupported and IOException |
| close | null | close(), repeated close supported |

Arrays up to 32 bytes, offsets -16..48, read slice lengths -16..48. **Negative unread slice length excluded** because it can invalidate internal cursor bounds. The deliberate invalid positive/zero slices and nulls are only synthetic tests of the measured implementation, not recommendations to call malformed APIs. No unbounded numeric arguments, arbitrary methods, or source code.

Each result is `{"value":...,"array":...,"error":...}`; array is the full resulting destination hex for read into a non-null fresh array, otherwise null. Void/error has null value. Error records exact exception simple class, not runtime-specific message text.

### Observation metrics

- `state`, `status`, `ready`, `items`: complete state/verification metadata or per-stream item records in fixture order.
- `results`, `errors`, `remaining`, `pushed`, `underlying_remaining`, `available`, `capacity_free`, `closed`, `mark_supported`.
- `remaining_equal`, `result_equal`: pairwise full equality matrices, including null/empty distinction. Closed nulls compare equal as observations only, not interchangeable cursor contents.
- `shadow_matched`, `error_count`, `closed_count`, `buffered_bytes`, `underlying_bytes`, `remaining_equal_pairs`, `result_equal_pairs`, `size`, `output_hex`, `diagnostic`. Buffered count excludes closed buffers; underlying byte count remains observable on the separate memory-source object. `size`/output are the canonical UTF-8 ASCII JSON item list plus newline, not raw source bytes.
- `initial`, `ok` and `api_error` are verified stages. Unsupported/mismatched/blocked stages contain null projections and never qualify as a valid repair.

### Important measured boundaries

- Single-byte unreads prepend one byte; separately unreading A then B exposes B,A; an array unread of A,B preserves A,B. Unread can insert bytes never consumed from the source.
- When the pushback buffer is insufficient, the unread fails without changing pending bytes in the tested profile. In contrast, on this JDK an invalid `unread(byte[],off,len)` with nonnegative length that fits the available capacity can reserve that many slots **before throwing**, exposing stale or zero bytes. Null whole-array unread fails before this reservation. This is a **version-specific observation**, not a portable exception-atomicity guarantee. Never rely on an invalid call to manufacture bytes.
- Exact skip may consume available bytes, then fail with EOFException. Ordinary skip reports actual consumption instead. Negative exact skip does no work even on a closed stream here; ordinary skip checks closed state.
- Zero-length bulk read returns 0 even at EOF when open. A positive-length read at EOF returns -1, and readNBytes/readAllBytes return empty hex. A close is different from EOF; most wrapper operations fail after close. The separately retained memory-source object may still expose unread bytes.
- Bulk reads preserve the untouched array prefix and suffix. Read-side invalid slice validation leaves the state and destination unchanged for this backing source. mark does not enable reset.

## Evidence and limitations

The Java probe uses the exact wrapper class (no overridden methods). Each stage observes wrapper availability/mark support and the independent underlying memory object's availability. It constructs a fresh shadow, replays all prior public calls, checks all results and the source cursor, and drains the shadow to verify the complete remaining sequence and EOF. It does not consume the primary wrapper to inspect state. Pending bytes are separated from the source suffix by the observed availability difference. Closed-state probes check expected IOException without draining. A pure-Python model predicts results; a second independent deque/free-cell ledger and full Cartesian decision oracle verify the model, JVM trace and optimizer. Malformed input outside the allowlist is rejected.

An export includes the fixed Java source, standalone Python replayer, chosen recipe, complete trace, named observations, and for each fixture `*.final` (canonical final item-list JSON bytes) and `*.evidence.json`. Replay works without the planner or repository. The receipt and its output contain user-supplied fixture bytes, so use only synthetic bytes. SHA256SUMS protects package integrity, not authenticity.

Native validation is local to the tested JDK and bounded memory semantics. No claim of correctness across JDK builds, custom sources, unusual error handlers, full parser semantics, real I/O or live systems. Tests do not prove all possible sequences. No user-demand or adoption study.

## Existing capabilities and references

Java already provides the stream methods, so this tool does not replace them. Its added capability is a cross-capacity, per-stage behavior receipt, constrained minimal-change search, exact error/remaining-byte and destination-state comparison, explicit runtime gating, and repeatable independent evidence.

- [Java SE 21 PushbackInputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/PushbackInputStream.html)
- [Java SE 21 ByteArrayInputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/ByteArrayInputStream.html)
- [Java SE 21 InputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/InputStream.html)
- [OpenJDK 21u PushbackInputStream source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/io/PushbackInputStream.java), inspected for behavior context; no source copied into this project. Observations are pinned to the locally tested runtime, not the moving branch.

Related distinct prior tools are BufferCursorReceipt (NIO buffer position/limit), ScannerCursorReceipt (lexical token consumption), and StreamPrefixReceipt (Stream short-circuit). None of those is the bounded unread/read/skip/EOF receipt here. Duplicate title/slug and pushback/unread keywords were screened in the existing repository and file library indexes; an empty search is not a universal novelty claim.

MIT license, including all inherited MIT notices. See README.ja.md and VALIDATION.md.
