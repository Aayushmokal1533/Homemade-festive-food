# Homemade Festive Food

A festive online storefront for homemade Indian sweets and snacks. Customers can browse products, choose quantities, apply eligible coupon codes at checkout, and send their order through WhatsApp.

**Live website:** https://homemade-festive-food.vercel.app/  
**GitHub repository:** https://github.com/Aayushmokal1533/Homemade-festive-food

## Website pages

| Page | File | Purpose |
|---|---|---|
| Home | `index.html` | Brand introduction and entry point to the store |
| Shop | `shop.html` | Product catalogue, product images, quantity selection and cart actions |
| Checkout | `checkout.html` | Cart summary, coupon application and WhatsApp order placement |

## Features

- Separate Home, Shop and Checkout pages
- Homemade festive sweets and snacks catalogue
- Product images and pricing
- Quantity controls and shopping cart
- Coupon codes with eligibility conditions
- Order summary and applicable charges
- WhatsApp-based order handoff
- Responsive layout for mobile and desktop
- Festive maroon, gold and cream visual theme

## Ordering

1. Open the [Shop page](https://homemade-festive-food.vercel.app/shop.html).
2. Browse the products and add the required quantities to your cart.
3. Open [Checkout](https://homemade-festive-food.vercel.app/checkout.html).
4. Review your cart and apply an eligible coupon, if available.
5. Select **Order on WhatsApp** to send the order details through WhatsApp.

The WhatsApp destination is configured in the website's order flow. The phone number is intentionally not displayed as plain text on the pages.

## Run locally

This is a static HTML website. You can run it locally by opening `index.html` in a browser, or serve the repository with any simple static web server.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

The site is hosted on Vercel:

https://homemade-festive-food.vercel.app/

The repository's `main` branch contains the website source files.

## Project structure

```text
.
├── index.html
├── shop.html
├── checkout.html
└── README.md
```

---

Made with care for festive homemade treats.
