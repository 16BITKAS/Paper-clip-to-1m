# Flip ledger rules

## Lot IDs

- Only **purchases** get a lot number. Household items that were not bought for the flip are **L000** (cost $0). Later purchases are **L001**, **L002**, … in purchase-date order.
- Extra costs and expenses (for example the 11/12 shipping-label printing) do **not** get a lot ID. Leave `lot_id` blank and use status `expense`. They still count against the bankroll and overall profit, and are shown as an **Expenses (no lot)** total under the per-lot P&L table — not as a row in that table.
- Keep purchase lot IDs sequential. If an expense is dropped from the lot series, renumber later purchase lots so there is no gap (the Vinted Nintendo buy became L005 after the label-printing expense lost its number).
- Listings whose source lot is not yet confirmed stay unassigned (blank `lot_id`). Their asking prices count in the headline Listed total but not in any lot's asking column.

## What counts as a purchase vs an expense

- A bought **item** (inventory, a lot, or an accessory purchased as a product) gets a lot ID even if it is used with another flip. The 11/02 $5.41 figure-8 power cable is a purchase (eBay order, status `bought`) and stays **L002**.
- Operating costs such as label printing, packing supplies, or similar fees are expenses and do not get a lot number.

## Refunds

- A purchase refund is a dated row on the same lot. Use status `refunded/pending` until the refund posts, then `refunded`. Record it as a negative `cost` so the lot's net cost decreases (the original purchase row keeps its paid amount). The refund credits the bankroll. It is not a sale and does not get a sale net.
