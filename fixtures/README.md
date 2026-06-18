# Fixtures — Format Reference

See `../README.md` (the starter root) for setup instructions, the copy command, checksum verification, and expected final positions.

This file documents the **fixture format** and the **chaos config keys** used in `scenario.json`.

---

## Fixture files

| File | Purpose |
|---|---|
| `parties.json` | Party identifiers, display names, and roles |
| `instruments.json` | Instrument definitions |
| `opening-balances.json` | Per-party per-instrument starting positions |
| `scenario.json` | ~15-step scripted scenario with chaos markers |
| `CHECKSUMS.sha256` | SHA-256 checksums for the four JSON files above |

---

## Scenario step fields

Each step in `scenario.json` has:

| Field | Type | Description |
|---|---|---|
| `step` | int | Sequential step number (1-based) |
| `command_id` | string | Client-supplied idempotency key — unique per logical transfer intent |
| `type` | string | `normal`, `double-submit`, `duplicate-event`, `out-of-order`, `lost-confirmation`, `crash-marker`, `concurrent-double-submit` |
| `from` | string | Sender party id |
| `to` | string | Recipient party id |
| `instrument` | string | Instrument id |
| `amount` | int | Units to transfer; `0` means no new instruction (phantom / probe step) |
| `notes` | string | Human description of the chaos or special behaviour |
| `chaos` | object | `SimLedger` chaos config (see below) |
| `running_balances_after` | object | Expected balances after this step settles (for debugging) |

---

## Chaos config keys

The `chaos` object tells your `SimLedger` how to behave for the step. All keys default to false / 0 when absent.

| Key | Type | Meaning |
|---|---|---|
| `double_submit_sequential` | bool | Submit the same `command_id` a second time sequentially before the first settles; the second call must be a no-op |
| `double_submit_concurrent` | bool | Two goroutines submit the same `command_id` simultaneously; exactly one instruction must be created and settled |
| `duplicate_event` | bool | The SimLedger emits the settlement event twice; the reconciler must deduplicate on event identity |
| `out_of_order` | bool | The SimLedger emits `SETTLED` before `PENDING`; the reconciler must converge regardless of arrival order |
| `lose_confirmation` | bool | The SimLedger drops the first confirmation; the caller must retry; must still settle exactly once |
| `crash_after_submit` | bool | Simulate a crash immediately after `Ledger.Submit` returns; the reconciler must recover via `Ledger.Status` on restart |
| `replay_event_for_command_id` | string | Re-emit a previously delivered event for the named `command_id`; the reconciler must not re-advance state |
| `idempotency_probe` | bool | Sentinel: re-drive all prior steps with their original `command_id`s and assert no new settlements occur |

When `chaos` is `{}`, the step is a normal happy-path transfer.
