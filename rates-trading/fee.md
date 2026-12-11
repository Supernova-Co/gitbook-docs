# Fees

Traders pay a **trading fee** when they trade and an **open interest (OI) fee** while they hold a position. All fees are paid in the market's collateral token. Rates are set per market; current values are shown in the app.

| Fee | When | Charged on | Launch rate |
| --- | --- | --- | --- |
| Trading fee | Each trade (open or close) | Fixed payment exchanged | 5 bps taker, 0 maker |
| OI fee | Continuously while open | Open notional, annualized | 15 bps / year |
| Vault early-withdrawal fee | Vault exit before maturity | Net assets withdrawn | 1% |
| Gas fee | Each action | Flat, from gas balance | ~$0.01 |

## Example used below

A **$1,000,000 notional** position, **30 days** to expiry, fixed rate **5% APR**.

```text
Fixed payment = $1,000,000 × 5% × 30 / 365 = $4,109.59
```

## Trading fee

```text
Trading fee = Fixed payment × Fee rate
```

The fee is charged on the fixed payment, **not on notional**, so it is small and the same for longs and shorts.

**Example (5 bps taker):** $4,109.59 × 0.05% = **$2.05**, paid by both sides.

| Side | Fixed payment | Fee paid | Net |
| --- | --- | --- | --- |
| Long (pays fixed) | Pays $4,109.59 | $2.05, added | Pays **$4,111.64** |
| Short (receives fixed) | Receives $4,109.59 | $2.05, deducted | Receives **$4,107.54** |

* **Taker** (market orders and vAMM trades): pays the taker fee.
* **Maker** (limit orders resting on the book): pays the maker fee, currently 0. A bid locks the order size plus the maker fee; the rate is fixed when the order is placed.

## Open interest fee

```text
OI fee = Open notional × Annual OI fee rate × Years held
```

Accrues every 12-second epoch on **both longs and shorts**, like a funding fee on perps: the cost of keeping a position open.

**Example (15 bps):** $1,000,000 × 0.15% × 30 / 365 = **$123.29**

After a partial close, the fee accrues only on the remaining notional.

## All-in cost

The OI fee is the main cost. In rate terms it moves your effective rate by about 15 bps:

| Side (held 30 days to expiry) | Quoted | Effective |
| --- | --- | --- |
| Long (pays fixed) | 5.00% | **≈ 5.15%** |
| Short (receives fixed) | 5.00% | **≈ 4.85%** |

The trading fee adds only ~0.25 bps per trade (5 bps × 5%).

## Vault early-withdrawal fee

Withdrawing from the vault before maturity costs **1% of net assets withdrawn**. The fee stays in the vault for the remaining depositors; it is not a protocol fee.

**Example:** withdrawing $50,000 early returns **$49,500**.

All vault withdrawals have a **15-minute delay**, before and after maturity. Exposure limits can also restrict withdrawals.

<a id="gas-balances"></a>

## Gas fee

About **$0.01 per action** (swap, deposit, withdrawal), paid from a separate pre-funded gas balance in the market's collateral token. When it runs low, supported flows top it up automatically from your funding account, then your wallet.

<a id="fee"></a>
