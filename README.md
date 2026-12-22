# Paydo Payment Gateway for PrestaShop

Accept online payments in PrestaShop via [Paydo](https://paydo.com).

## Requirements

- PrestaShop 8.0 or later
- The PHP cURL extension enabled for the shop, with outbound HTTPS access to `api.paydo.com`
- A PayDo business account and a project enabled for Checkout
- A public HTTPS shop URL that can receive PayDo payment notifications

## Installation

1. Download `paydo.zip` from the [latest release](https://github.com/PaydoW/prestashop-plugin/releases).
2. In the PrestaShop back office, go to **Modules → Module Manager → Upload a module** and upload the ZIP as downloaded.
3. Find **Paydo** in **Module Manager**, enable it if necessary, and click **Configure**.

## Set up the standard PayDo checkout

1. In your PayDo business account, go to **Projects → Projects List → Details** and open the project that will process the shop's payments. Check that the project has payment methods available for your shop. Copy its **Public Key** and **Secret Key**. [PayDo merchant guide](https://docs.paydo.com/merchant-account)
2. In **Paydo configuration** in PrestaShop, enter **Public Key** and **Secret Key** from that same project. Both keys are required for payments. When editing an existing configuration, leave **Secret Key** empty to keep the saved key.
3. Set **Enable Paydo payments** to **Yes**. Under **Internet Acquiring payment methods**, select **Use the standard PayDo checkout without a predefined method**. In this mode, customers select a method on the PayDo page. **Project ID** and **JWT Token** are only needed to sync individual methods.
4. Optionally enter a **Display Name** and **Description** for the checkout. The default name is **Paydo**. Click **Save**.
5. In PrestaShop, use **Copy** next to the read-only **IPN URL**. In the same PayDo project's **IPN** settings, add the URL as a **Checkout** notification and save it. PayDo must be able to reach it over HTTPS for PrestaShop to confirm payments automatically. [PayDo IPN guide](https://docs.paydo.com/merchant-account-new/payment-lifecycle/integration-flows/server-to-server/69f21b99ef0bd6d4e42e9125/69f21bfc4e68294bca180e58)

## Offer individual payment methods at checkout

1. In **Internet Acquiring payment methods**, select **Let customers choose a PayDo payment method on checkout**.
2. Enter **Project ID**, the project UUID from **Projects → Projects List → Details**. In PayDo, use **Settings → JWT Tokens → Add new token** to create a token with access to that project. Paste the token value in **JWT Token**. [PayDo payment methods guide](https://docs.paydo.com/merchant-account-new/payment-method-api/get-available-payment-methods), [PayDo merchant guide](https://docs.paydo.com/merchant-account)
3. Click **Sync from PayDo**. After syncing, make sure **Let customers choose a PayDo payment method on checkout** is selected again if you had just switched modes. Sync fetches the list. **Save** applies the checkout configuration.
4. Under **PayDo Hosted Page**, choose **Show the common PayDo payment page** to offer the general PayDo page alongside selected methods. Choose **Hide Hosted Page and show only enabled methods** to show just those methods.
5. Tick the methods you want under **Enabled PayDo methods** and click **Save**. Sync leaves newly listed methods unchecked. Keep at least one selected method if the common Hosted Page is hidden. After PayDo changes your project's methods, sync again and review the selection.

The customer picks a method in PrestaShop and completes the payment on PayDo. The module uses the JWT for method synchronization only.

## Verify the integration with a test order

1. Arrange a test payment with PayDo support. The module uses PayDo's live endpoints and has no sandbox switch. If PayDo directs you to make a live test payment, use a small amount supported by your project and payment method. A live test can charge the payer. [PayDo testing guidance](https://paydo.com/card-acquiring/)
2. In the storefront, add a product to a fresh cart and complete the customer, address, and delivery steps. Select **Paydo** (or your configured **Display Name**) and place the order. In individual-method mode, select an enabled method before placing it.
3. On the PayDo payment page, check the amount and currency, then complete the payment using the agreed test procedure.
4. In the PayDo account, verify the transaction in the intended project. In PrestaShop, open the matching order under **Orders → Orders** and confirm that it changes from **Pending Payment** to **Payment accepted** (or the shop's equivalent) after IPN verification. Returning to the shop in the browser can show a confirmation-in-progress message while the IPN is processed.

If you offer both checkout modes, test the common page and the individual methods you plan to use with fresh orders.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Paydo is missing from checkout | Check that the module is enabled, **Enable Paydo payments → Yes** is saved, and the shop's payment restrictions allow Paydo for the cart. In individual-method mode, keep the Hosted Page visible or select at least one synchronized method. |
| A specific method is missing or unavailable | Check that it is enabled in the PayDo project's **Payment Methods** and supports the customer's country and order currency. Run **Sync from PayDo**, tick it under **Enabled PayDo methods**, and click **Save**. |
| Sync returns HTTP 401, 403, or 404 | For **401**, check that **JWT Token** is valid and unexpired. For **403**, check its access to the project. For **404**, confirm that **Project ID** is the UUID of the intended project. If the token has an IP whitelist, check the shop server's outbound IP. |
| Checkout fails before reaching PayDo | Check that **Public Key** and **Secret Key** belong to the same active project. Check PHP cURL and outbound HTTPS access. Look for `[Paydo] Invoice creation failed` or `[Paydo] Invoice storage failed` in **Advanced Parameters → Logs**. |
| PayDo shows payment success, but the order is still pending | Verify that the PayDo project is sending **Checkout** IPN to the exact **IPN URL** shown by the module. Check the PayDo notification result and the shop server logs for failed delivery. In **Advanced Parameters → Logs**, look for `[Paydo]` verification messages and compare the PayDo transaction and PrestaShop order details. Verify the original payment before attempting another one. |
| Settings cannot be saved | Use a back-office account with permission to edit modules. Reopen **Configure** from **Module Manager** if the admin session expired. |

When contacting support, include the module and PrestaShop versions, order ID, PayDo transaction ID if available, and the relevant error message with credentials removed.

## Updating from an older version

1. Back up the shop files and database. Keep the existing Paydo module installed to preserve its settings and transaction history.
2. Upload the new `paydo.zip` through **Modules → Module Manager → Upload a module**. If Module Manager offers **Upgrade**, complete it there.
3. Confirm the new version in **Module Manager**, review the saved settings and **IPN URL**, and run the test-order checks above.

## Changelog

### 2.2.1

- Expanded the installation and upgrade guide, including required credentials, Checkout IPN setup, and optional individual payment methods.
- Added a test-order checklist and troubleshooting steps for checkout, method synchronization, and payment confirmation.

## Support

- [GitHub issues](https://github.com/PaydoW/prestashop-plugin/issues)
- [PayDo API documentation](https://github.com/PaydoW/paydo-api-doc)
- [PayDo support](https://paydo.com/contacts-page-customer-support/)

## License

This project is licensed under the [MIT License](LICENSE).
