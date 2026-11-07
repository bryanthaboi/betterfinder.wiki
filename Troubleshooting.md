# Troubleshooting

Start with `betterfinder-mod validate <path> --json`. Read the first error's file, JSON pointer or line/column, message and fix. Fix root errors before following secondary type failures. The [complete diagnostic catalog](Diagnostic-Codes) defines every stable code.

| Codes | Fix |
| --- | --- |
| `BF1001`–`BF1013` | Correct JSON, closed-object field names, required fields, author-prefixed ID and semantic-version ranges. Compare the generated manifest reference. |
| `BF2001`–`BF2031` | Correct script syntax/signatures/types. Await async calls; check optionals; return on every branch; bound loops; remove recursion and forbidden constructs. |
| `BF3001`–`BF3004` | Remove unreachable/unused code and add loop cancellation checks. |
| `BF4001`, `BF4010` | Declare the exact missing grant or rootId; choose an appropriate scope rather than widening every grant. |
| `BF4002`, `BF4003` | Remove unused or duplicate grants. |
| `BF4004`, `BF4005` | Prefer public HTTPS endpoints; explicitly justify any necessary private-network access. |
| `BF4006` | High-trust unrestricted execution warning. Prefer a curated broker; otherwise review full account authority before approval. |
| `BF4007`, `BF4008` | Use catalog broker operation names and the fields allowed for that permission kind. |
| `BF4009` | Move secret material out of settings into destination-bound credential handles. |
| `BF5001`–`BF5006` | Remove forbidden files, symlinks, escaping/case-colliding paths; add missing assets/manifest; reduce package size. |
| `BF5010`–`BF5012` | Data-only packages have no entry/handlers. Script packages need a matching runtime and entry extension. |
| `BF5020`–`BF5024` | Resolve dependency cycles, missing hashes, conflicts and self-dependencies. |
| `BF6001`–`BF6003` | Match host API/app versions and add a supported upper compatibility bound. |
| `BF7001`–`BF7009` | Fix IDs, command references, entry exports, hook versions/bindings and duplicate key chords. |
| `BF7010` | Make listing identity, version, compatibility, permissions and release metadata match the exact package. |
| `BF8001`, `BF8002` | Fix TypeScript type/syntax errors using the compiler message. |
| `BF8003`, `BF8004` | Remove sandbox-policy violations and computed/dynamic catalog access. |
| `BF8005`–`BF8007` | Investigate failed/timed-out/crashed runtime checks with the real host; never enable on an incomplete receipt. |
| `BF9001` | Preserve the failing package and version report; report validator disagreement to the maintainer. |
| `BF9002` | A check did not run. Use the real host dry-run path before enabling; do not suppress the incomplete check. |

The catalog also reserves `BF8001`–`BF8007` for script/runtime diagnostics; the current CLI adapter still maps many TS errors to the older `BF2xxx` codes shown in the generated mapping table.

TS messages include the original compiler number (for example `TS2322`). Policy `90001`–`90004` maps into package, forbidden-construct, containment and missing-export diagnostics. Use direct catalog calls so the validator can analyze permissions.

## Static pass but cannot enable

Inspect `checks` and the receipt's `ok`, not only the exit code. Ordinary CLI validation may exit 0 with a skipped dry run; `--strict` rejects an incomplete receipt. The app requires a passing runtime preflight and grants. CLI packaging alone does not establish runtime safety.

## Missing content or stale reload

Rebind a root if `fs.root` returns null. Handles can expire; request current invocation data instead of persisting handles. Confirm the contribution is wired by the app and has a matching surface grant. Failed reloads keep the previous generation; inspect diagnostics and logs before retrying. Watchdog failures can quarantine a mod or enter safe mode. Disable the failing mod, then restore a known-good snapshot through host management.

## Publication cannot complete

The index requires artifact/listing verification. If `validate --listing` is rejected as an unknown option, this is the known CLI/index contract gap; ask the validator owner to add that gate. Do not bypass index checks or replace signatures with placeholders.
