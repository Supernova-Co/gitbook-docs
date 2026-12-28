# Risks & Trust Assumptions

Rates Exchange positions depend on market execution, collateral, settlement, and the protocols supplying the underlying rates. A hedge changes an exposure; it does not remove every source of risk.

## Risks by activity

| Activity | What to understand |
| --- | --- |
| Borrowing with a rates hedge | The underlying loan can still be liquidated. A hedge can differ from the loan in benchmark, size, term, or payment outcome. |
| Lending with Yield Boost | The underlying deposit and the short position have separate risks. The short requires collateral and can be liquidated. |
| Trading rates | Changes in implied rates, floating accrual, fees, and exit prices affect the result. |

## Liquidation and payment shortfalls

Short positions can become liquidatable when collateral no longer meets the required health conditions. A long cannot be liquidated, but that does not eliminate the possibility of losses or of auto-deleveraging or matched recovery reducing its exposure and interrupting the intended hedge.

The vault is funded only by the Rates Exchange team and is not open to user deposits. Losses beyond what the vault and insurance fund can cover may reduce the payments available to market participants. Read [Liquidation & Loss Allocation](../market-mechanics/liquidation.md) alongside the guide for your product.

## Execution and withdrawal risk

An order may not fill at the desired rate or size. Closing a position depends on execution conditions. Funds backing positions or orders should not be treated as freely withdrawable.

Unusually large withdrawals are held for a short time before they are sent, as a safeguard against exploits and compromised accounts. Allow for this delay if you need funds by a specific time. See [Large withdrawals](../get-started/fund-and-withdraw.md#large-withdrawals).

## Underlying rates and protocol dependencies

Floating settlement depends on the rate information used by each market. The source protocol and the process that supplies its rate are part of the strategy's dependencies. See [Oracle](../market-mechanics/oracle.md).

Configured rate limits constrain the growth accepted in an oracle update. They vary by feed and are not a cap on overall trading losses. An update outside the allowed range can be rejected; if a required checkpoint is missing, settlement can be delayed until a valid checkpoint is available.

Smart contract failures and failures in connected services can affect funds or the ability to act. Keep the risks of an underlying lending protocol separate from those introduced by Rates Exchange.

## Audits

Audits provide evidence about a reviewed scope and version. They do not guarantee that every deployed component or future change is free of defects. See [Audits](audits.md).

## Operational security

The team treats operational security as seriously as contract security. Key management, access control, infrastructure, and incident response follow the Security Alliance's [Operational Security framework](https://frameworks.securityalliance.org/opsec/overview/).

## Security contact

To report a suspected vulnerability or security concern, email [security@rates.exchange](mailto:security@rates.exchange).
