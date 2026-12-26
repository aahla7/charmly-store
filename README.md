# Charmly Store

A small online shop built with Flask for selling handmade charms and crafts. Customers browse products by category, add items to a cart, and check out by paying through UPI. The shop owner manages products and verifies payments from an admin dashboard.


Live URL: https://charmly-store.onrender.com/

Health check:  https://charmly-store.onrender.com/api/health

## Features

**Storefront**
- Home page with featured products
- Shop page with category and subcategory filters, plus "New" and "Bestseller" filters
- Product pages with up to 5 images per product
- Cart and checkout pages
- Order confirmation page

**Admin dashboard** (`/admin`)
- Password-protected login
- Add products with name, description, price, category, emoji, badge, and images
- Delete products
- Toggle a product's out-of-stock status
- View orders and mark a payment as paid after checking the UPI transaction reference (UTR)

**Payments**
- Customers pay by UPI and enter the UTR of their transaction at checkout
- Orders are saved with the status `pending_verification` until the admin marks them `paid`

## Tech stack

- **Backend:** Flask, served with Gunicorn in production
- **Database:** Google Cloud Firestore (via `firebase_admin`)
- **Images:** Cloudinary (uploads are resized to 800×800 and auto-compressed)
- **Frontend:** Jinja2 templates, plain CSS and JavaScript in `static/`

## Project structure

```
.
├── app.py              # Flask routes: storefront, admin, and API
├── database.py         # Firestore and Cloudinary connections and helpers
├── requirements.txt    # Python dependencies
├── static/
│   ├── css/style.css
│   ├── js/main.js
│   └── images/
└── templates/
    ├── index.html, shop.html, product.html, cart.html, checkout.html, order_success.html
    └── admin/
        ├── dashboard.html
        └── login.html
```

## Setup

### 1. Clone and install dependencies

```bash
git clone https://github.com/aahla7/charmly-store.git
cd charmly-store
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Set up Firebase

1. Create a Firebase project and enable **Cloud Firestore**.
2. Create a service account key (Project settings → Service accounts → Generate new private key).
3. Either save the key as `firebase-key.json` in the project root, or paste its JSON contents into the `FIREBASE_CREDENTIALS` environment variable.

The `firebase-key.json` file is listed in `.gitignore` and must never be committed.

### 3. Set up Cloudinary

Create a free Cloudinary account and copy your cloud name, API key, and API secret. Product images are uploaded to a `charmly` folder.

### 4. Configure environment variables

Create a `.env` file in the project root (it is git-ignored):

```env
SECRET_KEY=replace-with-a-long-random-string
ADMIN_PASSWORD=replace-with-a-strong-password
UPI_ID=yourname@yourbank

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional if you are not using firebase-key.json
# FIREBASE_CREDENTIALS={"type": "service_account", ...}
```

| Variable | Purpose | Default if unset |
|---|---|---|
| `SECRET_KEY` | Signs the Flask session cookie | `charmly-secret-2026` (change this) |
| `ADMIN_PASSWORD` | Password for `/admin` | `charmly123` (change this) |
| `UPI_ID` | UPI ID shown on the checkout page | `your_upi_id@bank` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | none |
| `CLOUDINARY_API_KEY` | Cloudinary API key | none |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | none |
| `FIREBASE_CREDENTIALS` | Service account JSON as a string | falls back to `firebase-key.json` |

## Running the app

Development server:

```bash
python app.py
```

The site is then available at `http://127.0.0.1:5000`, and the admin dashboard is at `http://127.0.0.1:5000/admin`.

Production (example):

```bash
gunicorn app:app
```

## Data model

Products and orders are stored as Firestore documents.

**`products` collection**: `name`, `description`, `price`, `category`, `subcategory`, `emoji`, `bg_color`, `badge`, `badge_type` (`new`, `best`, or empty), `image`, `images`, `reviews`, `out_of_stock`

**`orders` collection**: `amount`, `subtotal`, `shipping`, `utr`, `status` (`pending_verification` or `paid`), customer name, email, phone, and address fields, `cart`, `created_at`

## Categories

Categories are defined in the `categories` list in `app.py`. Each category has an `id`, a display name, an emoji, and optional subcategories. The current categories are Keychains (Singles, Sets), Crochet (Pouches, Flowers, Mini Toys), and Fridge Magnets.

## Notes for contributors

- Change `SECRET_KEY` and `ADMIN_PASSWORD` before deploying. The defaults are hard-coded in `app.py`.
- Keep `.env`, `firebase-key.json`, and any other credentials out of version control.
