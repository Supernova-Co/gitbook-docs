# Supported Markets

Trade on [Rates Exchange](https://app.rates.exchange).

A market is defined by its underlying rate and expiry. Check both when choosing a market.

## Supported rate sources

| Protocol | Underlying rate | Network | Expiration schedule |
| --- | --- | --- | --- |
| Aave | USDC borrow rate | Ethereum mainnet | Monthly |
| Aave | USDT borrow rate | Ethereum mainnet | Monthly |

## Market schedule

- **Expires:** Last Friday of the month at 08:00 UTC. If that Friday is a holiday, the market expires the day before.
- **Opens:** Around one week before the previous market expires.

## Before trading

The network above identifies the underlying rate source. For the network and assets used to fund your Rates Exchange account, see [Fund & Withdraw](fund-and-withdraw.md).

Use the [app](https://app.rates.exchange/) to confirm which markets are open. Check the notional and required funds before placing an order. The quoted rate is annualized; your fixed payment also depends on notional and the time remaining until expiry.

See the [Glossary](../glossary.md) for position terminology and [Orders & Execution](../market-mechanics/order-book.md) for order behavior.

## Request a market

To request a market, email [team@rates.exchange](mailto:team@rates.exchange).
