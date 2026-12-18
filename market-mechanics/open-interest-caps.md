# Open Interest Caps

Each market limits how much open interest each side can hold. The cap keeps a market at a size its liquidity can absorb while that liquidity is still growing.

## Why markets are capped

- **Liquidations stay absorbable.** Open interest that is large relative to the liquidity behind it cannot be closed at a reasonable price. The cap keeps the largest possible liquidation within what the vault and order book can absorb.
- **The oracle stays honest.** The oracle rate comes from the underlying market, so open interest here must stay small relative to it. Otherwise a position could be large enough to pay for moving the underlying market itself.
- **Unknown risks stay bounded.** Any exploit or manipulation not caught by other safeguards still needs open interest to be profitable, so the cap limits its maximum payoff.

## How the cap changes over time

Each market uses one of two setups:

- **Fixed cap:** the cap stays the same for the whole term. This is the simplest option.
- **Growing cap:** the cap increases as maturity approaches, in line with the vAMM's depth. As contracts get cheaper, the market can absorb more of them in a forced close.

A growing cap follows this formula:

```text
Cap = Starting cap × min(Maximum multiple, √(Market term / Time remaining))
```

For example, with a quarter of the term left, the cap is √4 = 2 times the starting cap. It stops growing once it reaches its maximum multiple and stays flat until maturity. The starting cap and maximum multiple vary from market to market.

In both setups, the cap applies separately to longs and shorts, and Rates Exchange can change it manually.

## When the cap is reached

- **Trades that would push open interest above the cap revert.** This includes order-book matches that open new positions.
- **Trades that keep open interest equal or lower always pass**, even when the market is above its cap. Closing a position is never blocked by the cap.
- **Liquidations, foreclosures, and auto-deleveraging are never blocked** by the cap.
- **In [matched recovery](vault/vault-guardrails.md#matched-recovery), open interest can only shrink.**

## Related mechanics

- [Liquidation & Loss Allocation](liquidation.md)
- [Vault Guardrails](vault/vault-guardrails.md)
- [Market Parameters](key-parameters.md)
