# v1 Settlement-Core — Starter Pack

This is the provided fixture pack for the **v1 6h take-home** (chain-agnostic settlement core — Go + Postgres). Everything else — the data model, the migrations, the `SimLedger`, the reconciler, the Docker setup, the CI — is yours to build from scratch.

---

## What's in here

```
starters/v1-settlement-core/
├── README.md              ← you are here
└── fixtures/
    ├── README.md          fixture format + chaos config reference
    ├── parties.json       party identifiers and roles
    ├── instruments.json   instrument definitions
    ├── opening-balances.json  per-party per-instrument starting positions
    ├── scenario.json      ~15-step scripted scenario with chaos markers
    └── CHECKSUMS.sha256   SHA-256 checksums for all four JSON files
```

---

## How to use

Copy the `fixtures/` directory into the root of your submission repo:

```bash
cp -r starters/v1-settlement-core/fixtures ./fixtures
```

Your repo layout should then have:

```
your-repo/
└── fixtures/
    ├── parties.json
    ├── instruments.json
    ├── opening-balances.json
    ├── scenario.json
    └── CHECKSUMS.sha256
```

**Do not modify the fixture files.** Expected final positions are computed from the opening balances + scenario steps; a modification will produce wrong expected values.

---

## Verify checksums

From inside `fixtures/`:

```bash
# Linux
sha256sum -c CHECKSUMS.sha256

# macOS
shasum -a 256 -c CHECKSUMS.sha256
```

All four files must report `OK`.

---

## Expected final positions

After all scenario steps settle (including crash recovery), the correct final BOND-001 balances are:

| Party | BOND-001 |
|---|---|
| alice | 580 |
| bob | 780 |
| carol | 140 |
| **Total** | **1500** |

Conservation check: total must equal the opening-balances sum (1000 + 500 + 0 = 1500). Any other total means your reconciler has a double-count or unit-destruction bug.

`make scenario` must print these positions. Running `make scenario` a second time immediately after must produce **identical positions with zero new settlements** — that is the idempotency check.

See `fixtures/README.md` for full details on the scenario format and chaos config keys.
