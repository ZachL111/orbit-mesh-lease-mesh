# orbit-mesh-lease-mesh

`orbit-mesh-lease-mesh` is a compact SQL repository for distributed systems, centered on this goal: Implement an SQL distributed systems project for lease format conversion, using round-trip fixtures and lossless normalization checks.

## Problem It Tries To Make Smaller

This is intentionally local and self-contained so it can be inspected without credentials, services, or seeded history.

## Orbit Mesh Lease Mesh Review Notes

For a quick review, compare `quorum health` with `membership churn` before reading the middle cases.

## Working Pieces

- `fixtures/domain_review.csv` adds cases for quorum health and lease drift.
- `metadata/domain-review.json` records the same cases in structured form.
- `config/review-profile.json` captures the read order and the two review questions.
- `examples/orbit-mesh-lease-walkthrough.md` walks through the case spread.
- The SQL code includes a review path for `quorum health` and `membership churn`.
- `docs/field-notes.md` explains the strongest and weakest cases.

## Design Notes

The fixture data drives the tests. The code stays thin, while `metadata/domain-review.json` and `config/review-profile.json` explain what each case is meant to protect.

The SQL checks add a separate view over the domain review fixture.

## Example Run

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify.ps1
```

## Tests

That command is also the regression path. It verifies the domain cases and catches mismatches between the CSV, metadata, and code.

## Known Limits

The repository is intentionally scoped to local checks. I would expand it by adding adversarial fixtures before adding features.
