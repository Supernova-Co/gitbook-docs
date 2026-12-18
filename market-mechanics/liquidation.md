# Liquidation & Loss Allocation

A short can become liquidatable when its remaining collateral no longer meets the market's maintenance requirement. Whitelisted accounts then resolve it by taking it over, closing it through the market, or in an extreme scenario closing it against the longs. If collateral and market backing are insufficient, separate loss-allocation rules determine who bears the shortfall.

## Three ways to resolve an unhealthy short

| Route | Who can use it? | What happens to the short? |
| --- | --- | --- |
| **Foreclosure** | Whitelisted accounts initially, such as the insurance fund | Taken over: the caller assumes part of the short and its debt. |
| **Liquidation** | Whitelisted liquidators | Closed through the order book and vAMM, with the vault as backstop. |
| **Auto-deleveraging (ADL)** | Whitelisted liquidators | Closed against all longs, pro rata. |

All three execute without the holder's approval. Rates Exchange runs liquidation bots that monitor position health, including floating payments not yet written to balances (see [lazy settlement](vamm/settlement-accrual.md#lazy-settlement)).

<a id="liquidation"></a>

## When does a short become eligible?

A short becomes eligible when **LTV exceeds the market’s maintenance threshold**. See [Collateral Accounting](position-health.md#initial-and-maintenance-collateral) for the debt, collateral, and LTV calculations, and [Implied Rate & Mark Rate](vamm/README.md#mark-rate) for the price inputs.

**Liquidatable does not mean insolvent.** A short can breach its maintenance threshold while still having enough collateral to cover its marked debt. The purpose of intervention is to address that risk before the backing is exhausted.

Longs cannot be liquidated: their fixed payments for the full term are known and locked at entry, so they owe nothing further. Auto-deleveraging and matched recovery can still reduce their exposure, as described below.

<a id="standard-flow"></a>

## Shared checks before any route

1. **Cancel the target's resting orders.** Release the collateral reserved for them.
2. **Account for accrued floating payments.** Update the position's `base` balance before assessing health. Accrual can reveal a shortfall that was absent from the stored balance.
3. **Check eligibility.** Revert if the short does not breach the required health condition.

Order cancellation and eligibility checks execute atomically; a failed eligibility check reverts the cancellation.

<a id="liquidation-flow"></a>

## Liquidation: close through the market

An authorized liquidator closes some or all of the short through the available order-book and vAMM route, with the vault taking the other side of vAMM fills. The liquidator does not keep the short exposure. The target's collateral funds the close. Any uncovered closing shortfall is recorded against the vault.

Execution fees and price impact apply. Venue capacity can require a large position to be closed through multiple calls.

<a id="liquidation-bonus"></a>

### Liquidation penalty

The liquidation penalty is **1% of the position value closed**: the USDC spent buying the short back, not its notional. The liquidator receives 10% of the penalty. Of the rest, 90% goes to the vault and 10% to the protocol.

**Example:** a liquidation closes a short with **$1,000,000 notional**, 30 days before expiry, at a 5% rate. Its **position value** is $1,000,000 × 5% × 30 / 365 = $4,110, and it has $6,227 of collateral (66% LTV).

Closing the short means buying it back in the market, and a large buyback moves the rate. Suppose it pushes the rate from **5% to 5.5%**, so it fills at an average of about 5.25%. The buyback then costs $1,000,000 × 5.25% × 30 / 365 = $4,315 instead of $4,110.

|                                            | No price impact (5%) | With price impact (5% to 5.5%) |
| ------------------------------------------ | -------------------- | ------------------------------ |
| Cost of buying back the short              | $4,110               | $4,315                         |
| **Penalty (1% of that cost)**              | **$41.10**           | **$43.15**                     |
| Penalty to the liquidator (10%)            | $4.11                | $4.32                          |
| Penalty to the vault (90% of the rest)     | $33.29               | $34.95                         |
| Penalty to the protocol (10% of the rest)  | $3.70                | $3.88                          |
| Collateral left for the holder             | $2,076               | $1,869                         |

The final penalty and what the holder has left depend on the price the buyback gets. In a partial liquidation, so does the final LTV: closing half of this short would leave it at 51% instead of 49%. Trading fees are not included.

The penalty is paid from the position's remaining collateral and is limited to what remains. Any collateral left after the close and penalty stays in the position's isolated account.

<a id="foreclosure-flow"></a>

## Foreclosure: take over the position

Foreclosure transfers part of the short to the caller instead of trading it away. It is **whitelisted initially**.

The caller takes on a share of the short's notional and its debt. In return, it receives collateral worth that debt at the mark, plus a **bonus of 25% of that share's equity**. The rest of that share's equity stays with the position holder. A foreclosure takes 10–25% of the position, or all of it; a position with no equity left can only be taken over in full. The caller's resulting combined position must pass the stricter opening health check.

**Example:** the same short, with **$1,000,000 notional** and a **position value** of $4,110, has just reached the 66% liquidation threshold. Its collateral is therefore $4,110 / 66% = $6,227. The insurance fund forecloses 20% of it.

That 20% comes with 20% of the debt, **$822**, and 20% of the collateral, **$1,245**. The fund receives:

|                                         | Amount   |
| --------------------------------------- | -------- |
| Collateral to cover the debt taken over | $822     |
| Bonus: 25% × ($1,245 − $822)            | $106     |
| **Total to the insurance fund**         | **$928** |

The holder keeps the remaining 80% of the position and the rest of the collateral, $5,299, and the LTV falls from 66% to 62%.

The insurance fund uses part of its funds to take over distressed positions through foreclosure before they reach ADL.

<a id="adl"></a>

## Auto-deleveraging (ADL)

In extreme market conditions, liquidating through the market may no longer be feasible. The system does not become insolvent: the affected positions are auto-deleveraged (ADL) instead.

ADL closes the whole short against every long, pro rata. Each long's position is reduced by its share of the short's notional, and each long receives the same share of the short's collateral, up to the value of its debt at the mark (the TWAP mark rate, or the 3-day moving average in matched recovery). Any collateral above that is returned to the short's owner. No liquidation penalty applies.

- **At 100% LTV**, the short's collateral exactly matches its debt at the mark, so longs are closed at the mark.
- **Above 100% LTV**, there is less collateral than the debt is worth, so longs are closed at a worse price than the mark.

In [matched recovery](vault/vault-guardrails.md#matched-recovery), ADL is the only route for liquidating a short.

The mechanism reference identifies this internal call path:

```text
Manager.liquidate()                 # requires LIQUIDATOR_ROLE
  -> Manager._terminateShort()      # write-off branch
     -> vault.distributeBaseToLongs()
     -> vault.writeOffTrim()
```

## Further reading

- [Managing Collateral](../rates-trading/interactive-blocks.md)
- [Collateral Accounting](position-health.md)
- [Settlement](vamm/settlement-accrual.md)
- [Vault Guardrails](vault/vault-guardrails.md)
- [Risks & Trust Assumptions](../security/risks-and-trust-assumptions.md)
