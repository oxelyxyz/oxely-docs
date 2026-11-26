# Oxely Hedge

A market-neutral vault that aims to earn from funding payments and price differences, while keeping overall price exposure close to zero.

| | |
|---|---|
| Status | In research |
| Deposit asset | USDC (planned) |
| Risk profile | Moderate |
| Target return | Published at launch |
| Reporting | On-chain + weekly notes |

## How it plans to earn

The vault holds a long position and a short position of similar size in the same asset. If the price rises or falls, one side gains while the other loses, so they roughly cancel out. The vault aims to earn from the funding payments between those positions.

## What "market-neutral" does not mean

It does not mean risk-free. Funding can turn negative, a trading venue can fail, and fast price moves can cause losses before a hedge is adjusted.

## Main risks

Negative funding, venue or counterparty risk, imperfect hedges, and smart contract risk. See [Risks and controls](../04-risks.md).
