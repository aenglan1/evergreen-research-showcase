# Evergreen Research | Public Showcase

**An independent research portfolio focused on sports-market data quality, provenance, and reproducibility.**

The aim is to show how historical sports-market evidence can be collected, checked and documented without confusing an apparent signal with a verified observation. This is a read-only educational showcase, not an official product of any data provider, a sportsbook, an advisory service, or a live betting system.

> **Safety notice:** This is the official public showcase at `github.com/aenglan1/evergreen-research-showcase`. It does not sell picks, request deposits, connect wallets, distribute executable installers, or ask for passwords, API keys or account exports. Do not follow unsolicited links or payment requests claiming to represent it. No private repository, account or data access is required to read it.

## What the research examines

| Research area | Evidence standard |
|---|---|
| Historical data integrity | Stable event and market identifiers, original timestamps, and source provenance |
| Market history | Separate source and receiver clocks; quantify missing, stale and duplicate observations |
| Settled outcomes | Verify against official results; quarantine conflicts rather than guess |
| Order-book archives | Replay snapshots and deltas in recorded order, validate level quantities and flag missing sequence evidence |
| Trade reconciliation | Compare unique IDs, prices, quantities, source timestamps and pagination against venue records |
| Research reproducibility | Bounded samples, frozen inputs, documented exclusions and regression tests |

## A recent research milestone

A historical exchange-data integrity pilot covered seven sports: MLB, NBA, NFL, NHL, college football, college basketball, and soccer. Across the completed trade-comparison windows, 14,103 unique trade IDs matched the exchange's official public historical records, with matching price and quantity fields and timestamps within 1 ms. The pilot also replayed more than 1.8 million order-book records across the seven sports. These are observations, not independent bets or proof of a profitable strategy.

The selected college-basketball market had a depth file but no corresponding trade file. Source sequence IDs were absent, so order-book completeness remains unverified. The baseball comparison used independently corroborated first-pitch timing; other comparison windows were relative to the venue's recorded market close, not verified event starts. No closing odds are certified on the basis of these checks alone.

## Example: why two sources can disagree

**Synthetic example (invented, not a real wager):**

- Source A records an observation at 6:59:50 PM; Source B records another at 7:00:03 PM.
- The official event begins at 7:00:00 PM. Source B's observation is later than the cutoff.
- One source may show the same outcome using a different market or line identifier.
- The correct research disposition is to quarantine the comparison until identity, both outcomes, timestamps and official start time are established. Agreement alone is not validation.

## Research principles

1. Preserve observed evidence and distinguish missing information from a zero value.
2. Treat source disagreement, incomplete pagination, unmatched trade IDs and ambiguous event identity as explicit unknowns.
3. Never infer a user's execution from publicly reported trades; public data is not a personal account ledger.
4. Separate research verification from real-world profitability and financial decisions.
5. Prefer read-only, authorized data access; independently confirm stored results before declaring success.

## What's deliberately excluded

Private account records, wager history, balances, private contact details, credentials, environment files, infrastructure identifiers, private links, source datasets subject to redistribution restrictions, production configuration, and all live execution logic. The main research workspace remains separate and private. This repository contains documentation and synthetic illustrations only.

**Status:** Historical research in progress; no guarantee of profit, no signals, no investment or betting advice. Public feedback is welcome through ordinary GitHub channels; never share credentials or personal information.
