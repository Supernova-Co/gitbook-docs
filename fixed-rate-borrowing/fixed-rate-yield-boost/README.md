# Lend with Yield Boost

<a id="yield-boost"></a>
<a id="what-is-yield-boost"></a>

Yield Boost pairs your Aave deposit with a short rates position on Rates Exchange. Your capital stays on Aave, and the short swaps its variable yield for a fixed rate.

<a id="why-lenders-like-it"></a>

## Set your rate while you keep earning

Place a short-rate limit order at your target fixed rate through the **Yield Boost page on Rates Exchange**.

- **While you wait:** Your capital continues earning Aave’s variable lending yield.
- **If it fills:** The short locks in your selected fixed rate or better for the filled amount.
- **No fill, no trading fee:** If the order never fills, you keep earning Aave’s variable yield without entering the rates position. Gas costs still apply to applicable actions.

<a id="how-the-economics-work"></a>

The filled short receives its fixed payment at entry and pays the floating borrow rate over its term. Your Aave deposit earns the lending rate, so the selected fixed rate is not your exact combined yield.

## Example

You deposit **100,000 USDC** on Aave. The borrow rate is **4.5%**, pool utilization is **90%**, and the reserve factor is **10%**. Lenders earn the borrow rate only on the borrowed share of the pool, after the reserve factor, so your **lending rate** is:

```text
Lending rate = 4.5% × 90% × (1 − 10%) = 3.645%
```

Yield Boost sizes the short to the part of your deposit that earns the borrow rate:

```text
Short notional = 100,000 × 90% × (1 − 10%) = 81,000
```

Your limit order fills at a **5.5% fixed rate** with **30 days** until expiry. The fixed payment for the term is credited to the short's collateral at entry:

```text
Fixed payment = 81,000 × 5.5% × 30 / 365 = $366.16
```

Over the 30 days, with the borrow rate at 4.5%, the floating payments the short makes offset the Aave interest your deposit earns:

| | Without the boost | With the boost |
| --- | --- | --- |
| Aave lending interest (3.645%) | +$299.59 | +$299.59 |
| Floating payments made by the short (4.5% on 81,000) | — | −$299.59 |
| Fixed payment received at entry | — | +$366.16 |
| **Net over 30 days** | **$299.59 (3.645%)** | **$366.16 (4.455%)** |

{% hint style="info" %}
**Your boosted yield is not the fixed rate you trade at.** The short covers only the borrowed share of your deposit, after the reserve factor, so your yield is the fixed rate × utilization × (1 − reserve factor). Here that is 5.5% × 90% × 90% = **4.455%**, not 5.5%.
{% endhint %}

The offset is exact only while utilization stays at 90%. For what happens when utilization or the borrow rate moves, see [How Boost Yield Math Works](how-boost-yield-math-works.md).

## Get started

1. Open **Yield Boost**, connect your wallet, and choose a supported Aave lending market.
2. Review the short’s size, target fixed rate, expiry, required collateral, and fees.
3. Fund the required collateral on Rates Exchange, authorize trading, and place your limit order. Check its fill status before treating the hedge as active.

## Manage your position

- **Collateral:** The short has its own collateral, separate from your Aave deposit, and can be liquidated. Watch its health and add collateral when needed; a liquidated short stops boosting your deposit.
  - **Max rate coverage:** Collateral up to this amount keeps the short safe from liquidation while the implied and borrow rates stay at or below Aave's maximum borrow rate.

<a id="withdrawing-the-underlying-deposit"></a>

- **Withdrawals:** Your deposit remains subject to Aave’s risks and withdrawal rules. Withdrawing it does not cancel a waiting order or close a filled short. Review both when changing your deposit.

<a id="closing-the-hedge"></a>

- **Exit:** Cancel any unfilled order amount or close the filled short at available market terms. Closing can incur fees and leaves your Aave deposit unchanged.
- **Expiry:** Floating payments stop at the end of the term. The short's remaining balance is not returned automatically; [withdraw it](../../rates-trading/payments-and-pnl.md#at-expiry) yourself. **Auto-roll is upcoming and is not currently available.**

## Further reading

- [How Boost Yield Math Works](how-boost-yield-math-works.md)
- [Fund & Withdraw](../../get-started/fund-and-withdraw.md)
- [Managing Collateral](../../rates-trading/interactive-blocks.md)
- [PnL](../../rates-trading/payments-and-pnl.md)
- [Fees](../../rates-trading/fee.md)
