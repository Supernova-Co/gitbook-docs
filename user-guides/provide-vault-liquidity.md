# Provide Vault Liquidity

Rates Exchange vaults provide liquidity for rates trading through the vAMM. Deposit capital to receive vault shares and participate in the vault’s PnL.

- **How it works:** The vault takes the other side of vAMM trades and provides backing for liquidations.
- **PnL:** Trading fees, funding income or losses on its net exposure, and liquidation shortfalls drive the vault’s PnL. Changes in the implied rate do not change the vault’s value.
- **Share value:** Your shares represent a portion of the vault’s capital and accumulated PnL. Profits increase their value; losses reduce it.
- **Withdrawal delay:** A request becomes eligible for processing **15 minutes** after you submit it, both before and after maturity. This is a minimum wait, not a payout estimate. Check your request status and confirm the redemption completes before treating the funds as available.
- **Early-exit fee:** Withdrawing before maturity can incur a fee in vault shares. Those shares go to the protocol fee recipient, not to remaining LPs. For example, at a 1% fee, redeeming 1,000 shares allocates 10 to the fee recipient and pays you the redemption value of 990 shares. Check the applicable fee before requesting a withdrawal. Redemptions executed at or after maturity do not incur the early-exit fee.
- **Withdrawal limits:** Exposure limits can restrict withdrawals to keep enough capital backing open positions.

## Further reading

- [Vault Mechanics](../market-mechanics/vault/README.md)
- [Vault Guardrails](../market-mechanics/vault/vault-guardrails.md)
- [Liquidation & Loss Allocation](../market-mechanics/liquidation.md)
- [Risks & Trust Assumptions](../security/risks-and-trust-assumptions.md)
- [Lend with Yield Boost](../fixed-rate-borrowing/fixed-rate-yield-boost/README.md)
