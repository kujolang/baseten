# baseten repository hardening

Reviewed `main` at `2454cc2626e6845e1ffd3e36bbb0bf8abd6ec755`. Verified code commit is `07c57de842020837119e335e5bed9bdc8f1ba661`. This Kujo package provides OpenAI-compatible deployment chat. Tests use Kujo 1.10.0 and deterministic injected transport. Where the provider release script runs driver tests, they resolve imports from the AI SDK source at `f3126dded28102f40d0ddecd50a559105c66f905`.

| ID | Priority | Area | Finding and evidence | Status |
| --- | --- | --- | --- | --- |
| HTTP-01 | P2 | Native transport and failure semantics | `src/baseten.kujo` did not reject every invalid HTTP status before treating the value as a provider response. Injected fixtures failed the new assertion on the audit base. The native boundary now rejects values outside the integer range 100–599 through its existing error shapes. | Fixed |

The release script covers native request construction and response decoding. The source review for this finding traced public exports, the injected and default transport boundaries, and valid HTTP error handling. This package does not own agent context, persistence, queues, or concurrency. The change adds no I/O, dependencies, or public options. Legitimate HTTP statuses, wire payloads, request authentication, exports, and formats are preserved. Performance was not benchmarked for this error-path correction. No downstream change or live service verification was required.

| Command | Before | After |
| --- | --- | --- |
| `KUJO_MODULE_PATH=<AI SDK checkout> bash scripts/release_quality_gate.sh` | 8 tests passed | 9 tests passed |
| `kujo test-run -v tests/native_tests.kujo` with regression added | New assertion failed | Passed as part of release gate |
| `git diff --check` | Clean checkout | Passed |

## Native transport result verification

Reviewed this boundary on `main` at `8777b662e5755169d51cc8fc74f2b654efaa2296`. When a native transport returned a plain dictionary, the Result match did not handle that value. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 10 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.
