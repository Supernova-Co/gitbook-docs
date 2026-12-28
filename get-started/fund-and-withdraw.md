# Fund & Withdraw

Use [Rates Exchange](https://app.rates.exchange) to manage the funds used for your rates positions.

Your Rates Exchange position is separate from any loan or lending deposit you hold on Aave. Funding your Rates Exchange account does not create or repay an underlying loan, and withdrawing from it does not withdraw your underlying lending deposit.

## Your accounts

| Account | What it holds |
| --- | --- |
| Wallet | Your tokens outside Rates Exchange, used to fund your account and receive withdrawals. |
| Funding account | Deposited tokens available to move into an isolated account, cover gas top-ups, or withdraw. These funds do not back positions. |
| Isolated account | Funds allocated to a specific market. Only funds in this account back positions in that market. |

Funds in your wallet, funding account, or another market’s isolated account do not count toward a position’s collateral.

## Fund your account

{% stepper %}
{% step %}
### Connect your wallet

Open [Rates Exchange](https://app.rates.exchange) and select **Connect Wallet**. Connect the wallet you intend to use to fund your account.
{% endstep %}

{% step %}
### Deposit USDC or USDT

Deposit the token that matches your market into your Rates Exchange funding account. Confirm the amount, transfer network, and destination before authorizing the deposit.
{% endstep %}

{% step %}
### Allow for gas and confirm your deposit

Swaps, deposits, and withdrawals typically cost **$0.01 per action**, paid from a separate gas balance in the same token. When it runs low, Rates Exchange can automatically top it up from your funding account and, if needed, your wallet.

After the deposit completes, confirm the funds appear in your funding account's available balance. Funds used for gas top-ups are kept separately from that balance. See [Gas balances](../rates-trading/fee.md#gas-fee).
{% endstep %}
{% endstepper %}

## Enable One-Click Trading (1CT)

One-Click Trading is required to trade through the Rates Exchange Trading Terminal. Authorize a session in your wallet to submit trading actions without approving each one separately. When the session expires, authorize a new one to continue trading.

1CT is available **only through the Rates Exchange frontend**. API clients cannot use this authorization method.

The session covers **trading actions only**. It does not authorize deposits or withdrawals, which require separate wallet approval.

Funding, fees and collateral requirements apply as normal.

## Withdraw funds

{% stepper %}
{% step %}
### Review your positions and orders

Check whether funds are committed to open positions or resting orders. Your total balance should not be assumed to be fully available for withdrawal.

Removing collateral from an open short must leave the position within its required health limits. See [Position Health](../market-mechanics/position-health.md).
{% endstep %}

{% step %}
### Withdraw available funds

Choose USDC or USDT and an amount within your available funding balance. Confirm the destination and transfer network, then authorize the withdrawal.

The withdrawal described here uses the app’s relay flow and can charge your protocol gas balance. Where direct ClearingHouse withdrawals are enabled, they apply only to your available funding credit, not to open positions. Direct transactions require network gas. See [Gas fee](../rates-trading/fee.md#gas-fee).
{% endstep %}

{% step %}
### Confirm the funds arrived

Once the transfer completes, confirm the USDC or USDT has arrived at the destination on the selected network. A decrease in your Rates Exchange balance alone does not confirm receipt.
{% endstep %}
{% endstepper %}

## Large withdrawals

As a safeguard against exploits and compromised accounts, unusually large withdrawals are held for a short time before they are sent. Several withdrawals made close together count as one. Most withdrawals are not affected.

If your withdrawal is held:

- **It is sent automatically.** The app shows it as queued, with the expected send time. You do not need to submit it again.
- **Trading still works.** You can open, manage, and close positions as usual.
- **Other withdrawals wait.** New withdrawals, and deposits approved by signature, are paused on your account until the queued one completes.
- **Keep the funds available.** If your available funding balance falls below the queued amount, the withdrawal can fail. The app shows the reason, and the funds stay in your account.

The hold is automatic and follows the same rule for every account. It only delays when the withdrawal is sent.

## Need help?

Email [team@rates.exchange](mailto:team@rates.exchange) for help with funding or withdrawals.

## Further reading

- [Borrow at a Fixed Rate](../fixed-rate-borrowing/user-guide-one-click-fixing-rate/borrow-at-fixed-rate-from-aave-morpho.md)
- [Lend with Yield Boost](../fixed-rate-borrowing/fixed-rate-yield-boost/README.md)
- [Closing & Expiry](../rates-trading/payments-and-pnl.md#close-position)
- [Position Health](../market-mechanics/position-health.md)
- [Fees](../rates-trading/fee.md)
