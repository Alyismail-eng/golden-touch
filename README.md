# جولدن تاتش | Golden Touch

متجر تجميل فاخر (RTL / عربي) — Mobile-first e-commerce storefront.

## Live

GitHub Pages: https://alyismail-eng.github.io/golden-touch/

## Features

- Firebase Auth (Google Sign-In + redirect fallback for mobile)
- Firestore products, orders, store settings, role bootstrap (first user = admin)
- Per-user cart isolation (`gt_cart_${uid || guest}`)
- Coupons (percent / fixed), COD + Vodafone Cash
- Full admin panel
- Demo products fallback when offline

## Stack

Single-file `index.html` · Tailwind CDN · Firebase v10 modular · Cairo font
