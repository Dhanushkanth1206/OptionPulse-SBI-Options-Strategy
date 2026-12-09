# Performance analysis notes

## Dashboard summary values

The supplied screenshots show these summary-card totals:

| Month | 9:15 AM entry | 9:16 AM entry |
|---|---:|---:|
| October 2026 | ₹8,813 | ₹5,175 |
| November 2026 | ₹5,363 | ₹4,425 |

Adding the displayed cards gives ₹13,988 for October, ₹9,788 for November, and ₹23,776 across both displayed months.

## What these values mean

These are dashboard-reported strategy P&L values. They should be described as simulated/mark-to-market results because the supplied Python code prints `PAPER BUY` and calculates P&L from live prices; it does not place live orders.

## Why P&L is not the same as return percentage

A percentage return needs a denominator. For a long CE+PE position, a simplified premium outlay is:

`(CE entry premium + PE entry premium) × lot size × number of lots`

A simplified gross return calculation is:

`P&L ÷ premium outlay × 100`

This is not necessarily the correct capital-at-risk or margin-return denominator for every strategy. State which denominator you use. Net results should account for brokerage, taxes, exchange charges, slippage and other costs.

## Metrics to calculate from complete trade-level data

- Number of valid trading sessions
- Target-hit percentage
- Stop-loss and trailing-stop counts
- Average winning P&L
- Average losing P&L
- Profit factor
- Maximum drawdown
- Average and median time to exit
- Gross and net P&L
- Entry-time comparison using the same dates and assumptions

The screenshots alone do not provide enough information to independently validate a 15–25% return per lot.


## SBI contract and premium reference supplied by the project owner

The strategy is configured for SBI options only and buys the CE and PE legs at the same time. At the start of the October monthly-expiry period, the stated reference premiums were CE ₹28 and PE ₹23. With a lot size of 750 and one lot per leg, the combined premium outlay at those reference prices is ₹38,250 before charges.

This ₹38,250 is not a valid denominator for every daily trade unless those exact premiums were paid for that trade. For each session, calculate the premium outlay using that session's actual CE entry premium plus PE entry premium, multiplied by the applicable lot size and number of lots. If the CE and PE have the same strike and expiry, the position is a long straddle; if the strikes differ, it is a long strangle-style position instead.
