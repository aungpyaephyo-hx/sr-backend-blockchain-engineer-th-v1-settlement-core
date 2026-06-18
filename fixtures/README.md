# v1 Settlement-Core Fixtures

This directory contains the fixture pack for the v1 6h take-home assignment. It is **read-only** — do not modify any of the JSON files. Expected final positions are computed from these inputs; a modification will produce wrong expected values.

---

## Files

| File | Purpose |
|---|---|
| `parties.json` | Party identifiers, display names, and roles |
| `instruments.json` | Instrument definitions |
| `opening-balances.json` | Per-party per-instrument starting positions (before any scenario step) |
| `scenario.json` | ~15-step scripted scenario with chaos markers |
| `CHECKSUMS.sha256` | SHA-256 checksums for all four JSON files |

---

## Checksum verification

From the `fixtures/` directory:

```bash
sha256sum -c CHECKSUMS.sha256
```

Expected output: all files `OK`. If any file is `FAILED`, restore from the original provided pack.

On macOS, use `shasum -a 256 -c CHECKSUMS.sha256`.

---

## Scenario format

Each step in `scenario.json` has:

| Field | Description |
|---|---|
| `step` | Sequential step number (1-based) |
| `command_id` | Client-supplied idempotency key — **unique per logical transfer intent** |
| `type` | `normal`, `double-submit`, `duplicate-event`, `out-of-order`, `lost-confirmation`, `crash-marker`, `concurrent-double-submit` |
| `from` | Sender party id |
| `to` | Recipient party id |
| `instrument` | Instrument id |
| `amount` | Units to transfer (Decimal) |
| `notes` | Human description of the chaos or special behaviour |
| `chaos` | Structured chaos config for `SimLedger` (see below) |

### Chaos config

The `chaos` object tells your `SimLedger` how to behave for this step:

| Key | Type | Meaning |
|---|---|---|
| `delay_finality_by` | int | Delay the finality event by N subsequent events |
| `duplicate_event` | bool | Emit the settlement event twice |
| `out_of_order` | bool | Emit `SETTLED` before `PENDING` for this instruction |
| `lose_confirmation` | bool | Drop the first confirmation; caller must retry |
| `crash_after_submit` | bool | Simulate a crash immediately after `Ledger.Submit` returns |

When `chaos` is `{}` or all values are default (false/0), the step is a normal happy-path transfer.

---

## Expected final positions

After all 15 steps have settled (including crash recovery for any in-flight instructions), the correct final BOND-001 balances are:

| Party | BOND-001 |
|---|---|
| alice | 580 |
| bob | 780 |
| carol | 140 |
| **Total** | **1500** |

Conservation check: the total must equal the sum of opening balances (1000 + 500 + 0 = 1500). If your reconciler produces a different total, units have been created or destroyed — that is a bug.

`make scenario` must print these positions. Running `make scenario` a second time immediately after must produce **identical positions with zero new settlements** — that is the idempotency check.

---

## How to use

1. Copy `fixtures/` into your repo root (or reference it from your `make scenario` target).
2. Load `parties.json`, `instruments.json`, `opening-balances.json` as seed data.
3. Drive `scenario.json` steps through your service's submission + reconciler path, passing `chaos` config to your `SimLedger`.
4. After all steps complete (including crash recovery), print final positions and verify against the expected values above.
