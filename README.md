# Shopping Cart - NopCart Payment Modules

Easy to install payment configuration for the NOP Design (NopCart) JavaScript shopping cart.
Hosted checkout via PlugnPay Smart Screens v2 (`https://pay1.plugnpay.com/pay/`).

## Downloads by NopCart version

### NopCart v4.4.x (current — v4.4.0 and newer)

* **Smart Screens v2** — gateway hosted checkout (`/pay/`)
  - [Download](./NopCart_v4.4.x/nopcart_4.4_ss2_module.zip)
  - Source: [./NopCart_v4.4.x/src/](./NopCart_v4.4.x/src/)
  - Docs: [package README](./NopCart_v4.4.x/README.md) · [INSTALL.txt](./NopCart_v4.4.x/INSTALL.txt)

Package overview: [./NopCart_v4.4.x/README.md](./NopCart_v4.4.x/README.md)

## Installation

For complete instructions, open the README inside the zip (or the linked docs above).

### NopCart 4.4.x — Smart Screens v2

1. Download [nopcart_4.4_ss2_module.zip](./NopCart_v4.4.x/nopcart_4.4_ss2_module.zip).
2. Edit `nopcart.js`: set `PaymentPublisherName` (PnP username), email, cards, and currency under **PnP Gateway Settings/Options**. Leave `PaymentPostAuth` as `no`.
3. Upload the updated `nopcart.js` over the cart’s existing file (and optional `language-*.js` packs if needed).
4. Add the sample checkout form from the comments in `nopcart.js` to your checkout page (`ACTION=https://pay1.plugnpay.com/pay/`).

- Quick install: [NopCart_v4.4.x/INSTALL.txt](./NopCart_v4.4.x/INSTALL.txt)
- Field / setting reference: [NopCart_v4.4.x/README.md](./NopCart_v4.4.x/README.md#configuration-nopcartjs--smart-screens-v2)

## Usage

### Smart Screens v2 (hosted)

* Hosted checkout at `https://pay1.plugnpay.com/pay/`.
* NopCart builds the order on the storefront, then posts to PlugnPay for card entry.
* NopCart does **not** collect sensitive payment data at checkout.
* Authorization is auth-only (`pb_post_auth=no`); capture / void / refund in PlugnPay Merchant Admin.
* Compatible with NopCart **v4.4.0** and newer (tested against v4.4.0).

## Repository layout

```
shopping-cart-NopCart/
  README.md
  NopCart_v4.4.x/             # current (4.4.x) — Smart Screens v2
    README.md
    INSTALL.txt
    nopcart_4.4_ss2_module.zip
    src/                      # nopcart.js + language packs + install notes
```

## Support

Provided AS IS. See [PlugnPay docs](https://docs.plugnpay.com/) and the module README for integration details.
