# Nordic Homes

An online furniture and home-goods shop built with Django.

## Features

- Home page and shop with products grouped by category; product pages by slug.
- Product images get thumbnails made automatically (300×300, Pillow).
- Session-based cart: add, change quantities, remove. The cart count and total in the menu update live with HTMX.
- Checkout creates an order with the customer's name, address and phone, and its items.
- Sign up, "My account" with order history, and editing account details.

## Project layout

```
nordichomes/
├── nordichomes/  settings and URLs
├── core/         home, shop, sign-up, account
├── product/      Category and Product
├── cart/         the session cart, cart pages and HTMX partials
└── order/        Order and OrderItem
```

## Run it

```bash
cd nordichomes
python -m venv venv && source venv/bin/activate
pip install "django~=4.2" pillow
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Add categories and products in the Django admin (`/admin/`).

Built with Django 4.2, SQLite, HTMX and Pillow.
