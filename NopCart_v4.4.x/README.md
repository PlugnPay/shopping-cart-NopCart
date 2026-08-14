# NopCart v4.4.x — PlugnPay Payment Module

Package for NOP Design (NopCart) JavaScript Shopping Cart **v4.4.0 and newer**.

## Choose a module

| | Smart Screens v2 |
|---|---|
| Download | [nopcart_4.4_ss2_module.zip](./nopcart_4.4_ss2_module.zip) |
| Source | [src/nopcart.js](./src/nopcart.js) |
| Checkout | Hosted `https://pay1.plugnpay.com/pay/` |
| Card data on your server | No |
| Auth mode | Auth-only (`pb_post_auth=no`); settle in PlugnPay Admin |
| Status | Current for this cart |

## Smart Screens v2 (hosted)

- Source: [src/](./src/) (`nopcart.js`, optional `language-*.js`, `README.txt`)
- Download: [nopcart_4.4_ss2_module.zip](./nopcart_4.4_ss2_module.zip)
- Quick install: [INSTALL.txt](./INSTALL.txt)
- Install notes: [src/README.txt](./src/README.txt)

Hosted checkout at `https://pay1.plugnpay.com/pay/`. Configure the **PnP Gateway Settings/Options** section in `nopcart.js`, overwrite the cart’s `nopcart.js`, and wire the sample checkout form from the file comments onto your checkout page.

Optional language packs (`language-en.js`, etc.) can be included in the page **before** `nopcart.js`.

Converted from Smart Screens v1 (`pay.cgi`) using the PlugnPay SS v1→v2 field mapping (e.g. `publisher-name` → `pt_gateway_account`, `card-amount` → `pt_transaction_amount`, `item#` → `pt_item_identifier_#`).

### Install steps

1. Download [nopcart_4.4_ss2_module.zip](./nopcart_4.4_ss2_module.zip).
2. Edit `nopcart.js` — update **Options for Everyone** and **PnP Gateway Settings/Options** (see configuration table below).
3. Upload the modified `nopcart.js` over the existing file in your NopCart install (`chmod 644`).
4. Add the sample HTML form from the comments in `nopcart.js` to your checkout page (posts to `https://pay1.plugnpay.com/pay/` and calls `CheckoutCart()`).

### Configuration (`nopcart.js` → Smart Screens v2)

| Setting in `nopcart.js` | Posted field | Notes |
|---|---|---|
| `PaymentPublisherName` | `pt_gateway_account` | Your PlugnPay username |
| `PaymentPublisherEmail` | `pb_confirmation_sending_email_address` | Confirmation email |
| `PaymentCardsAllowed` | `pb_cards_allowed` | e.g. `Visa,Mastercard` |
| `PaymentCurrency` | `pt_currency` | Uppercase ISO code (`USD`) |
| `PaymentShipinfo` | `pd_collect_shipping_information` | `yes` / `no` (legacy `1`/`0` accepted) |
| `PaymentDisplayItems` | `pd_display_items` | `yes` / `no` — line items on `/pay/` |
| `PaymentSuccessLink` | `pb_success_url` | Optional thank-you URL |
| `PaymentPostAuth` | `pb_post_auth` | Must remain `no` (auth-only) |
| *(fixed)* | form `ACTION` | Must remain `https://pay1.plugnpay.com/pay/` |

Line items use `pt_item_identifier_#`, `pt_item_quantity_#`, `pt_item_cost_#`, `pt_item_description_#`. Totals use `pt_subtotal`, `pt_shipping_amount`, `pt_tax_amount`, `pt_transaction_amount`.

## Development layout

```
NopCart_v4.4.x/
  README.md
  INSTALL.txt
  nopcart_4.4_ss2_module.zip
  src/
    nopcart.js
    README.txt
    language-*.js
```
