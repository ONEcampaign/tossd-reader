---
description: What the eight TOSSD amount columns are, from commitments and disbursements to reflows, net flows, and mobilised private finance.
---
# About the amount columns

Published TOSSD data has eight amount columns in thousands of US dollars: `usd_commitment`, `usd_disbursement`, `usd_reflow`, and `usd_amount_mobilised`, each in current prices and in constant 2024 prices (with a `_deflated` suffix). [Columns, presets, and units](../reference/columns.md) has the full table. `get_tossd(units=...)` rescales all eight (see [Converting units](../reference/query.md#converting-units)), and [`compare_years`](../reference/verbs.md#tossd_reader.verbs.compare_years) reads `usd_disbursement_deflated` by default. Use the deflated columns to compare years and the current-price columns to match one year's published totals.

## Commitments and disbursements

`usd_commitment` is a formal obligation made in the reporting year to provide resources to a recipient or activity. `usd_disbursement` is the transfer of funds in the reporting year. An activity can report a commitment in one year and disbursements over several later years, so a year's disbursements include payouts against earlier commitments.

## Gross disbursements, reflows, and net flows

`usd_disbursement` is a gross flow. `usd_reflow` is capital returned to providers in the year, such as loan principal repayments, equity divestments, and returned grants. Net flow is `usd_disbursement - usd_reflow`, using the same units and price basis.

## Mobilised private finance

`usd_amount_mobilised` is private commercial capital mobilised by official interventions, such as syndicated loans, guarantees, credit lines, and direct equity participation.

<!-- prettier-ignore -->
!!! warning
    Keep `usd_amount_mobilised` separate from `usd_disbursement`. Official headline totals for [Pillar I and Pillar II](pillars-and-aggregates.md) use `usd_disbursement` alone.

## Related

- [Columns, presets, and units](../reference/columns.md). Reference table of all eight amount columns and schema properties.
- [How to compare totals across years](../how-to/compare-years.md). Step-by-step instructions for constant-price time-series queries.
- [Why TOSSD totals rise](comparability.md). Analysis of inflation, provider expansion, and structural breaks across 2019 to 2024.
