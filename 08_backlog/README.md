# BCTCI Enhancements Backlog

This folder tracks enhancements that improve alignment with the Beyond Cracking the Coding Interview (BCTCI) strategy.

## Source of truth

- `08_backlog/bctci-enhancements.csv`

## Status lifecycle

- `pending`: defined but not started
- `in_progress`: actively being worked
- `blocked`: cannot proceed due to dependency or missing input
- `ready_for_review`: implementation done, waiting validation
- `completed`: accepted and closed
- `cancelled`: intentionally dropped

## Priority scale

- `P0`: critical for strategy fidelity or data integrity
- `P1`: high-value, near-term
- `P2`: useful, medium-term
- `P3`: nice-to-have

## Impact and effort scales

- `impact`: high / medium / low
- `effort`: high / medium / low

## Ready-next selection rule

Use this deterministic order when picking `next`:

1. Exclude `completed` and `cancelled`.
2. Exclude items with unmet `depends_on`.
3. Rank by `priority` (`P0` > `P1` > `P2` > `P3`).
4. Tie-break by `impact` (high > medium > low).
5. Tie-break by `effort` (low > medium > high).
6. Tie-break by oldest `last_updated`.

## Command safety

- Mutating commands must default to dry-run.
- Changes apply only when `apply=true` is explicitly passed.
- Dry-run output must include planned file edits and row-level diffs.
