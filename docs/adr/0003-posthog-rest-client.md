# ADR-0003: a PostHog REST client that we write, not `posthog-js-lite`

Status: accepted, 2026-11-29. Not yet applied. Ticket #34. It settles Decision 7 of ADR-0002.

## Context

- ADR-0002 chose PostHog for the feature flags and the analytics. The choice of client was waiting for a spike.
- The spike put `posthog-js-lite` 4.14.0 (`@posthog/core` 1.69.2) in `app.ts`. It ran against a local mock server on web, macOS, the iOS simulator and the Android emulator.
- The spike is on the local branch `spike/posthog-lite`, commit 397a9d9. The report is `docs/spikes/posthog-lite.md`.

## What the spike found

- The library works, but only with 5 overrides:
  - `getPersistedProperty` and `setPersistedProperty`: the core reads storage synchronously. Exact SQLite is async, so the spike keeps a copy in memory and writes it back after each answer.
  - `fetch`: to set `exactTimeout`.
  - The protected `_initPromise` and the private `_flush`: hacks for an Exact web bug.
- The Exact web bug: during an answer, a timer that is armed inside a promise `.then` throws. `arm()` in `host/web-js/ts-fetch.js` checks `answering.call` but not `answering.promiseCall`.
- On web, async methods also lose `this`, and a background flush timer does not live after the answer.
- Size: the web JS grows by 27 KB gzip. The macOS `app.hbc` grows from 13 KB to 199 KB.

## Decision

- Write a small client in `analytics.ts`, about 40 lines. Use `await` only, with no timers.
- It POSTs to the flags endpoint and POSTs batch capture. Each `fetch` sets `exactTimeout`.
- It stores the flags cache, an anonymous UUIDv7 `distinct_id` and the event queue in a `kv` table in `habits.db`, with the current `sqlite.open` grant.
- The answer that calls `capture` also calls `await flush()`. Events that fail to send go with the next answer.
- Callers use only `flag(name)` and `capture(event, props)`.
- The client creates no person profiles and sends no `$feature_flag_called` events. The person can opt out.

Rejected: `posthog-js-lite`. Two of the overrides reach into the library's private parts, so a library update can break them without warning. The library also adds the size listed above.

## Consequences

- The new grant `net.fetch https://us.i.posthog.com` (or a proxy origin) needs one new binary for each native platform. After that, updates go out OTA.
- The consent screen, the device-id disclosure and the privacy-label update are part of #34.
- If Exact fixes the `.then` timer bug, compare `posthog-js-lite` again.
- The upstream Exact issue for the bug is on hold.
