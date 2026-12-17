# Release History

*****************

## Release ONDEWO S2T Python Client 7.8.0

### Improvements

* Tracking API Version [7.8.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.8.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.7.0

### Improvements

* Tracking API Version [7.7.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.7.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.6.3

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `loguru` is a runtime dependency. 7.6.2's `utils/keycloak.py` logs through it, but it was declared only in the `dev` extra, so importing the client from a wheel installed on its own raised `ModuleNotFoundError: No module named 'loguru'`; every environment that also installed `dev` hid it.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `test_runtime_imports_are_declared.py` (shared verbatim by every python SDK) fails for any third-party module the package imports that is not a declared runtime dependency.

*****************

## Release ONDEWO S2T Python Client 7.6.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Offline-token start-up, as ondewo-nlu-client has it: `ClientConfig.refresh_token` (appended as the last field) hands the client a Keycloak *offline* refresh token instead of a password, and the client then never sends a password grant. `KeycloakTokenProvider(refresh_token=...)` (appended as the last parameter) starts with a `grant_type=refresh_token` exchange and auto-refreshes exactly as on the password path. Keycloak's brute-force detection counts failed LOGINS, so N processes booting at once with one technical user are a burst the realm penalises, while N refresh grants of one offline token are not (measured: 3/10 password grants accepted at 0 ms spacing, 10/10 refresh grants).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak config needs `password` OR `refresh_token`; when both are set the token wins, and a refused token is never answered with a password login. The token is redacted from the config's repr like the password, takes part (hashed) in the shared-provider registry key, so two token-only configs of different tenants never share a provider, and the `token_expiration_in_s` window is armed on both paths.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Tests: `test_client_config_refresh_token.py` and the offline-token classes of `test_keycloak_refresh_resilience.py`, both shared verbatim by every python SDK.

*****************

## Release ONDEWO S2T Python Client 7.6.1

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: a failed refresh no longer ends the background refresh thread. Any exception from the token endpoint (a 502 from a proxy, a DNS failure, a restarting Keycloak, a dead offline session) escaped the thread target and killed it, and nothing re-armed it, so the access token lapsed for the life of the process. The thread now survives every failure and retries with backoff.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: the per-call (lazy) refresh in `KeycloakTokenProvider.authorization_metadata()` honours the same failure backoff as the background thread, so a Keycloak outage no longer turns every gRPC call into a token request sent while the provider lock is held.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A token that is still valid keeps being served when its refresh fails inside the 30 s expiry leeway; only an EXPIRED token raises. It raises `KeycloakAuthenticationError` whatever failed underneath: network errors (`requests.ConnectionError`, `Timeout`, `OSError`), a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` and a non-numeric `expires_in` are all mapped to it with the original exception chained. A malformed response no longer changes any provider state.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `KeycloakTokenProvider.stop()` (and so `__del__`) skips the thread join once the interpreter is finalizing, so process exit on CPython >= 3.13 no longer prints "Exception ignored while calling deallocator". A token response without an `access_token` is reported by its field names only, never its values (a token response is credential material).

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) One Keycloak refresh implementation, byte-identical across the ondewo python SDKs (nlu, csi, s2t, sip, survey, t2s, vtsi): failed refreshes back off with full jitter from 5 s doubling up to 300 s, the background thread and the per-call path share that backoff, and a success resets it. Each failure logs one WARNING with the attempt number, the retry delay and how long the current token stays valid; the first success afterwards logs one INFO. No credential appears in either line.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The token-endpoint HTTP timeout is 10 s (was 30 s): a refresh runs under the provider lock that every call reads its bearer token through, so this bounds how long a hung Keycloak can stall the client. Quoted Keycloak error bodies are cut at 500 characters.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `KeycloakTokenProvider` accepts `random_fn` (the jitter source, appended as the last parameter); the backoff is measured from the moment a failure is recorded, so an attempt that hung for the whole timeout does not schedule a retry that is already due.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New `test_keycloak_refresh_resilience.py`, shared verbatim by every python SDK: every failure kind, the backoff ladder and its bounds, the shared lazy and background backoff, the still-valid-token path, 16 threads during an outage (one token request), a real daemon thread recovering after three different failures, malformed responses, credential-free logs, `stop()` during interpreter finalization and the credential-keyed provider registry.

*****************

## Release ONDEWO S2T Python Client 7.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Tracking the unreleased ondewo-s2t-api 7.6.0 on
  `feature/OND236-120-barge-in-cancel`: the turn-detection conversation context and per-call end-of-turn fields,
  `UtteranceDetectionOptions.min_audio_chunk_size`, the pipecat Smart Turn fields, and the per-request
  partial-transcription period `UtteranceDetectionOptions.transcribe_not_final_period_seconds` (with its pipeline
  default `StreamingSpeechRecognition.transcribe_not_final_period_seconds`). Stubs regenerated with
  ondewo-proto-compiler 5.15.3.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `StreamingSpeechRecognition.transcribe_not_final`
  is now `optional bool` (wire-compatible), so `HasField("transcribe_not_final")` tells an explicit `false` apart
  from unset. Unset means the server default, now `true`; an explicit `false` opts out.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) End-of-speech candidate:
  `TranscribeStreamResponse.end_of_speech_candidate` marks the chunk where S2T found the end of the caller's speech
  and its turn detector held the utterance open (not finished, an uncertain hold band, or the minimum endpointing
  delay). Only under server-side turn detection, never on a final, at most once per pause. With non-final results on
  it is a flag on that chunk's partial, without them one non-final response with the current text; the final still
  follows (or the utterance continues). Opt in with `TranscriptionReturnOptions.return_end_of_speech_candidate`
  (default `false`), fixed per stream like `return_start_of_speech`.

### Improvements

* Tracking API Version [7.6.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.6.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Generated with ondewo-proto-compiler 5.17.0: new
  runtime floors `requires-python >=3.10`, `protobuf>=7.35.1,<8` and `grpcio>=1.85.1` (the stubs refuse an older
  runtime at import); `.pyi` stubs from mypy-protobuf 5.1.0.

*****************

## Release ONDEWO S2T Python Client 7.5.1

### Bug Fixes

* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) **`ClientConfig` printed the mutual-TLS private key in clear text.** `ondewo-client-utils` 4.1.0 added `grpc_client_cert` / `grpc_client_key` to `BaseClientConfig` and declared the key `repr=False`, but this class overrides `__repr__` and ignored that flag, so `repr()` / `str()` rendered the PEM. `grpc_client_key` and every other field declared `repr=False` now render as `***REDACTED***`.
* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) Dependency: `ondewo-client-utils>=4.1.1` on Python >= 3.12 (`>=3.2.0` below, which has no client-key field).
* Regenerated with [ondewo-proto-compiler 5.15.3](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.3), which fixes the build check on hyphenated `.proto` files (`speech-to-text.proto`). The Makefile no longer passes `EXTRA_PROTO_DIR=ondewo-s2t-api/googleapis/google/`: the API ships no `googleapis` directory and imports only the well-known types bundled with `grpc_tools`.

*****************

## Release ONDEWO S2T Python Client 7.5.0

### Improvements

* Tracking API Version [7.5.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.5.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.4.2

### Bug Fixes

* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Regenerated with [ondewo-proto-compiler 5.13.0](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.13.0).
* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Tooling: `conventional-pre-commit` now runs before `giticket` at the commit-msg stage - with giticket first, its `[OND221-2830] fix: ...` rewrite was no longer valid Conventional Commits and every commit on a ticket branch failed. `README.md` is prettier-ignored where `.prettierrc` sets `useTabs` and markdownlint's MD010 de-tabs the same blocks, and the codegen `docker run` invocations no longer pass `-it`, which fails outside a TTY.

*****************

## Release ONDEWO S2T Python Client 7.4.1

### Bug Fixes

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) **A client could silently authenticate as a different user.** `get_keycloak_token_provider` keyed its shared-provider registry on `id(config)` — the memory address of the `ClientConfig`. The service interfaces keep only the grpc channel, so the config passed to the usual `Client(config=ClientConfig(...))` becomes unreachable the moment the client is built; CPython then reuses that address for the next `ClientConfig`, and the `WeakValueDictionary` handed the new client the previous user's still-alive token provider. The second client authenticated as the first user — including when its own credentials were wrong or belonged to nobody at all. Any process that builds more than one client with different identities was affected, and the failure is silent: calls succeed, they are simply made as the wrong principal. The registry is now keyed by a SHA-256 of the credential set (`keycloak_url`, `realm`, `client_id`, username, `password`, `token_expiration_in_s`, `keycloak_verify_ssl`), so two configs share a provider exactly when a shared provider would behave identically for both, and never otherwise. The digest is hashed rather than stored as a plain tuple so the password does not end up in a module-level dict or in that frame's locals, where a traceback renderer printing locals would expose it. Same fix as `ondewo-nlu-client` 7.0.2 and `ondewo-csi-client` 5.4.1.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) **`ClientConfig` printed its credentials in clear text.** `@dataclass` generates a `__repr__` that renders every field, so `log.debug(f"...{config}")` — or any traceback carrying locals — wrote the Keycloak `password` and the gRPC certificate to the logs. That is not hypothetical: a repository-wide sweep in ondewo-vtsi found this class among its leaking dataclasses, and the real staging password was observed on a developer console this way. `repr()` and `str()` now render `password` and `grpc_cert` as `***REDACTED***`. An unset or empty secret still renders as `None` / `''` rather than as the marker: `***REDACTED***` reads as "this is set and sensitive", which is actively misleading when the real fault is that nobody set it — usually the very thing being debugged.
* **Behaviour change** for anyone who parsed the repr: read the attribute (`config.password`, `config.grpc_cert`) instead. Only the rendered text changed — the fields themselves, equality and `dataclasses.asdict()` are untouched.

*****************

## Release ONDEWO S2T Python Client 7.4.0

### Improvements

* Tracking API Version [7.4.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.4.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.3.1

### Bug Fix

* [OND231-604](https://ondewo.atlassian.net/browse/OND231-604) Fix bugs in generate_services script.

*****************

## Release ONDEWO S2T Python Client 7.3.0

### Improvements

* Tracking API Version [7.3.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.3.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.2.0

### Improvements

* Tracking API Version [7.2.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.2.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.1.0

### Improvements

* Tracking API Version [7.1.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.1.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 7.0.0

### Improvements

* Tracking API Version [7.0.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.0.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 6.1.0

### Improvements

* Tracking API Version [6.1.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/6.1.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 6.0.0

### Improvements

* Tracking API Version [6.0.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/6.0.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.7.1

### Improvements

* Added functionality to pass grpc options to grpc clients based
  on [ONDEWO CLIENT UTILS PYTHON 2.0.0](https://github.com/ondewo/ondewo-client-utils-python/releases/tag/2.0.0)

*****************

## Release ONDEWO S2T Python Client 5.7.0

### Improvements

* Tracking API
  Version [5.7.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.7.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.6.0

### Improvements

* Tracking API
  Version [5.6.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.6.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.5.0

### Improvements

* Tracking API
  Version [5.5.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.5.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.4.0

### Improvements

* Tracking API
  Version [5.4.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.4.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.3.0

### Improvements

* Tracking API
  Version [5.3.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.3.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.2.0

### Improvements

* Tracking API
  Version [5.2.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.2.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.1.0

### Improvements

* Tracking API
  Version [5.1.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.1.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 5.0.0

### Improvements

* Tracking API
  Version [5.0.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/5.0.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 4.0.0

### Improvements

* Tracking API
  Version [4.0.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/4.0.0) ( [Documentation](https://ondewo.github.io/ondewo-s2t-api/) )

*****************

## Release ONDEWO S2T Python Client 3.4.0

### New Features

* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) -Refactored automatic release
* Added endpoint to client for user language models

*****************

## Release ONDEWO S2T Python Client 3.3.0

### New Features

* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Improved automated release process

*****************

## Release ONDEWO S2T Python Client 3.2.0

### New Features

* Proto complier introduced as submodule.
* Proto generation is dockerized.
* Libraries are updated.

*****************

## Release ONDEWO S2T Python Client 3.1.2

### New Features

* Delegate proto generation to ondewo-proto-compiler.

*****************

## Release ONDEWO S2T Python Client 3.1.1

### New Features

* Update examples in examples/ondewo-s2t-wit-certificate.ipynb notebook.
* Add boolean registered_only option in ListS2tPipelinesRequest.

*****************

## Release ONDEWO S2T Python Client 3.1.0

### New Features

* [[OND231-338]] -
  Add mute_audio field in TranscribeStreamRequest.

*****************

## Release ONDEWO S2T Python Client 3.0.0

### New breaking Features

* [[OND231-334]] -
  Rename Description, GetServiceInfoResponse, Inference and Normalization messages to include S2T

*****************

## Release ONDEWO S2T Python Client 2.0.0

### New breaking Features

* All configuration fields in the request messages TranscribeStreamRequest and TranscribeFileRequest have been replaced
  by a single configuration message TranscribeRequestConfig, which allows for more configuration possibilities,
  including changing the speech-to-text pipeline during streaming.
* Instead of a single transcription text of type string, the response messages TranscribeStreamResponse and
  TranscribeFileResponse now include a list (repeated field) of Transcription messages, each of which contains a
  transcription text (str) and a score (float).
* Update examples in _/example_s folder.

*****************

## Release ONDEWO S2T Python Client 1.5.0

### New Features

* Compatible with ONDEWO-S2T 1.5.* GRPC server

*****************

## Release ONDEWO S2T Python Client 1.4.1

### New Features

* added to the pypi

*****************

## Release ONDEWO S2T Python Client 1.4.0

### Improvements

* Compatible with ONDEWO-S2T 1.4.* GRPC server

### Known issues not covered in this release

* More examples of using the API are needed

*****************

## Release ONDEWO S2T Python Client 1.3.0

### New Features

* First public version

### Improvements

* Open source

### Known issues not covered in this release

* CI/CD Integration is missing
* Extend the README.md with an examples usage

*****************
