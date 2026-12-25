# Build an online shop

Customers add items to a cart and place an order through WhatsApp, or pay by DuitNow QR or bank transfer. There's no card payment, so you confirm each payment yourself.

![The product list](images/en/site-catalogue.jpg)

## 1. Switch the shop on

In **Site Settings**, under **Active Website Modules**, tick **Online Shop (Products & Orders)** and save. It's already on for a new site.

## 2. Set up payment

In **Site Settings**, find **Basic E-Commerce & Checkout Settings**.

![Shop settings](images/en/settings-shop.jpg)

1. **Currency Symbol** starts as RM.
2. Tick **Enable WhatsApp Order Checkout** to take orders by WhatsApp. It uses the WhatsApp number in **Contact & WhatsApp**, so fill that in first.
3. Tick **Enable DuitNow QR / Manual Bank Transfer Checkout** to take transfers. Add your bank name, account number and account holder. You can upload your DuitNow QR image too.
4. **Low stock at** is the count at which a product is marked Low Stock. It starts at 3.
5. **Cancel Unpaid Orders After (Hours)** puts stock back on sale when nobody pays. It starts at 48. Type 0 to never cancel.
6. Save.

Check the account number twice. If there's no WhatsApp number and no bank details, the shop stops taking orders.

Unticking both boxes doesn't close the shop while a WhatsApp number is saved. To close it, turn off its module.

## 3. Add products

1. Open **Products** and click **Add Product**.
2. Fill in the name, category and price.
3. To show a crossed-out old price, fill in **Original / Compare Price (Optional)**.
4. Add a photo. Use the same shape for every product, so the list looks tidy.
5. Type a **Stock Quantity (Optional)** if you want the shop to count stock. Leave it blank if you make items to order.
6. Leave **Active** ticked and click **Create**.

![Adding a product](images/en/product-form.jpg)

## 4. Put the shop on a page

Either load the **Basic E-Commerce Shop** layout in the [Page Builder](Page-Builder), or add a **Products Shop** section to any page. Tick **Show Category Filters** if you sell several kinds of things.

The layout adds four sample products if you don't have any yet. They're added when you save the page as **Live**, and visitors can see them, so add your own first or delete the samples.

The section shows 60 products at a time. If you have more, customers click **Load more**.

The **Storefront** theme is made for small shops and cafes, with an order button that's always in reach.

![The Storefront theme](images/en/theme-storefront.jpg)

## 5. Place a test order

Sign out, add something to the cart and order it with each payment method you've turned on.

![The cart](images/en/cart.jpg)

What the customer sees:

1. They fill in their name and phone number, and an address if you deliver.
2. With WhatsApp, a message with the order opens, ready for them to send to you.
3. With DuitNow or bank transfer, they see your QR and account details.
4. They also get a private link to check the order's progress.

![The order page a customer sees](images/en/order-status.jpg)

The cart stays filled if a customer reloads or opens another page in the same tab. It keeps only the products. Their name and phone number aren't saved in the browser.

Then open **Orders**, check that it arrived, and delete it.

## 6. Get told about new orders

Turn on email or Telegram alerts in [Settings and alerts](Settings-and-Alerts), and tick **New Shop Orders**.

## Each day

1. Open **Orders** and check your bank app for payments.
2. Set the payment to **Paid** once the money is in.
3. Set the order to **Confirmed**, then **Completed** when it's delivered.

[Products and orders](Products-and-Orders) explains each status and how stock is counted.

## Before you open

- Add a page with your delivery, refund and privacy terms, and link to it in the [footer](Colours-Fonts-Header-Footer#footer).
- Say how much delivery costs. The shop doesn't add shipping to the total.
