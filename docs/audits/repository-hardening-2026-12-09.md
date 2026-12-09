# openai repository hardening

## Native transport result verification

Reviewed this boundary on `main` at `db6216152ad974a47f39a374fe3866a783391051`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 12 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.

## JSON diagnostic follow-up

Reviewed `main` at `6c0adb90dfbacfc101469eee987938fe23d72e44`. Commit `69aeab005c76f94838ede77abea99c2b9dae58ad` preserves unquoted literals in valid JSON diagnostics when no decoded string contains the credential. Plain-text and structured credential redaction remain in place. The new error response fixture first failed with a JSON parse error.

The source review covered the native Responses API, model discovery, tool result and completion receipts, and the SDK native response driver. The runtime enforces finite request and response limits. The package depends on the exact pinned AI SDK commit and defines no hosted worker, local prompt builder or persistent state. The provider descriptor and native adapters retain their existing response shapes. No performance change is claimed.

The full offline gate passed 13 tests on Kujo 1.6.0 and 1.10.0. The source consumer smoke passed both fixtures. `git diff --check` passed. No live service or published tag was touched.
