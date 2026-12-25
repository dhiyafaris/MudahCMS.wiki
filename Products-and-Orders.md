# Products and orders

New to the shop? Start with [Build an online shop](Build-an-Online-Shop).

## Products

![The product list](images/en/products.jpg)

| Field | Notes |
| --- | --- |
| **Product Name** | |
| **Category** | Customers can filter by it. Spell it the same way each time. |
| **Price** | |
| **Original / Compare Price (Optional)** | Shown crossed out beside the price |
| **Short Summary** | One line on the product card |
| **Full Description** | Not shown by the built-in themes. Put what customers need in the short summary. |
| **Stock Status** | **In Stock**, **Low Stock** or **Out of Stock** |
| **Stock Quantity (Optional)** | Type a number to have the shop count for you |
| **Active** | Untick to hide the product without deleting it |
| **Featured (themes can highlight it)** | The built-in themes don't use this. A custom theme can. |

There are no size or colour options. Add each one as its own product, for example "Batik shirt, M" and "Batik shirt, L".

## How stock is counted

This only happens for products with a stock quantity.

- Placing an order takes the items out of stock straight away.
- When the count reaches the **Low stock at** number, the product is marked **Low Stock** and you get an alert, if alerts are on.
- At zero it shows **Out of Stock** and can't be ordered.
- Cancelling an order puts the items back. Reopening it takes them out again, or as many as are left.

When you restock a product that has run out, type the new number and save. It goes back on sale by itself. A product you marked **Out of Stock** yourself while it still had stock stays that way until you change it.

If orders come in while you're editing a product, saving it doesn't undo the stock they used, unless you changed the quantity yourself.

## Orders

![Orders](images/en/orders.jpg)

Each order has two statuses. Change either one and click **Update**.

**Payment**

| Status | Meaning |
| --- | --- |
| **Not paid yet** | A new WhatsApp order |
| **Payment being checked** | A new DuitNow or bank order. Check your bank app. |
| **Paid** | The money has arrived |
| **Payment failed** | It didn't go through |
| **Refunded** | You sent the money back |

**Order**

| Status | Meaning |
| --- | --- |
| **Received** | Just came in |
| **Confirmed** | You've accepted it |
| **Completed** | Delivered or collected |
| **Cancelled** | Not going ahead. Stock goes back. |

Changing a status here doesn't move any money. Refunds are done from your own bank.

> Don't rely on a screenshot of a receipt. Look for the money in your bank account before you set an order to **Paid**.

## Unpaid orders

An order that's still new and unpaid is cancelled after 48 hours, and its stock goes back on sale. Orders with a payment being checked get three times as long. Confirm the order or mark it paid to keep it.

A Super Admin or client can change the number in **Site Settings**, under **Cancel Unpaid Orders After (Hours)**. Type 0 to switch it off.

## What the customer gets

- A private page showing the order and its status. The link works for 90 days.
- An email receipt, if they gave an email address and the site can send email.
- For WhatsApp orders, a ready-written message to send you.

If a customer clicks the order button twice, or tries again after losing the connection, you still get one order.

## Delete an order

Deleting an open, unpaid order returns its stock. Deleting a paid or completed one doesn't. For your records, it's better to set an order to **Cancelled** than to delete it.

## Export

Click **Export CSV** to download the orders for Excel or Google Sheets. The file has names, phone numbers and addresses, so store it carefully.

## If the shop is closed

A notice in the admin area tells you when customers can't order. It means no payment method is ready: add a WhatsApp number, or tick the bank transfer box and fill in your account number, in **Site Settings**.

## Limits

- 50 different products per order, and 99 of each
- 5 orders a minute and 20 an hour from the same connection, to stop spam
- 10 unpaid orders in two hours from the same visitor
