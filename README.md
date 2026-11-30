# Community-Driven Food Price Comparison & Budget Optimization System

**Food Price Optimizer** — *Know the price before you go.*

A Flask web app where shoppers share the food prices they see, compare them across stores, and plan a grocery basket that fits their budget.

| | |
|---|---|
| **Group** | Philippine Six Seveners |
| **Course** | S-CSPC212 - Discrete Structures |
| **Section** | BCS22 |
| **Type** | Web-based prototype |

## Developers

- [Jeff Ezekiel F. Belnas](https://github.com/jeffkkiel)
- [Justin Matthew O. Quintela](https://github.com/Conflow24)
- [Ian Kyle F. Trinidad](https://github.com/niqn)

---

## The Problem

Food prices differ by store, location, and date. It is hard to know which store is cheapest, or whether last week's price still applies, especially on a limited budget.

This system keeps community-submitted price records in one place and answers a practical question: **where should I buy my groceries to spend the least?**

The project focuses on Cavite (such as Bacoor, Dasmariñas, and Imus). The city list also includes other places in the Philippines and abroad.

---

## Features

| Page | What you can do |
|---|---|
| **Register / Log in** | Create an account with a username and password. All other pages require login. |
| **Dashboard** | See community stats (users, stores, foods, updates today) and the 3 latest price reports. |
| **Search** | Search a food name from the navbar. Results are grouped by city. |
| **Add Price** | Choose or add a product and store, then enter quantity and total price. The price per item is computed for you. A product image is optional. |
| **Browse Products** | Filter by category and see each product's most recently reported price and number of stores. |
| **Product Page** | See the price history of a product in every store that sells it. |
| **Optimize Budget** | Choose a city, budget, and basket to compare costs. |
| **Day Summary** | Pick a date and see all prices reported that day (Manila time). |
| **My Contributions** | See every price you submitted, with totals. |

**Categories:** Fruits, Vegetables, Meat, Seafood, Chilled, Frozen, Snacks, Sweets, Beverages, Rice & Grains, Canned Goods, Condiments, Household, Bakery

---

## How the Budget Optimizer Works

1. Choose a city that has recorded prices, and enter your budget.
2. Add quantities to your basket. A running total shows how much budget is left.
3. Click **Calculate plan** to get:
   - the lowest price for each item and which store has it
   - the plan total, and whether it is within or over budget
   - what each store would charge for the whole basket, with missing items listed
   - the cheapest single store that has everything
   - how much you save by splitting your shopping instead

The optimizer uses each store's current recorded price. It does not count travel cost or time.

---

## Discrete Structures Applied

| Concept | Where it appears |
|---|---|
| **Sets** | The products, stores, and basket items are sets. The number of stores that sell a product is a set's cardinality (`COUNT(DISTINCT store_id)`). |
| **Relations** | `product_stores` relates Products and Stores (many-to-many), with price as an attribute. Foreign keys also link each price report to a listing and a user. |
| **Functions** | Price per item is `f(total, quantity) = total / quantity`, where `quantity ≥ 1`. In a chosen city, the optimizer maps each product to exactly one cheapest listing (ties are broken by store name). |
| **Propositional logic** | A price is saved only if the form (F), category and location (V), store (S), and product (P) checks all pass: `Save = F ∧ V ∧ S ∧ P`. By De Morgan's law, it is rejected when `¬F ∨ ¬V ∨ ¬S ∨ ¬P`. |
| **Predicate logic** | Let `Sells(s, i)` mean store `s` has a price for item `i`. A store is complete if `∀i ∈ Basket, Sells(s, i)`. It is incomplete if `∃i ∈ Basket, ¬Sells(s, i)`. |
| **Algorithms** | The optimizer finds the lowest price per item, totals each store's basket, then sorts complete stores first by total. The app also filters search results and groups them by city. |

---

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite, Flask-SQLAlchemy, Flask-Migrate
- **Security:** Flask-Login, Flask-WTF (CSRF protection), Werkzeug password hashing
- **Frontend:** Jinja2, HTML, CSS, vanilla JavaScript, Font Awesome
- **Hosting:** PythonAnywhere

---

## Getting Started

You need **Python 3.10+** and **Git**.

```bash
git clone https://github.com/jeffkkiel/Community-Driven-Food-Price-Comparison-Budget-Optimization-System.git
cd Community-Driven-Food-Price-Comparison-Budget-Optimization-System

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
flask --app run db upgrade     # create the database
python run.py
```

Open **http://127.0.0.1:5000** and register an account. A new database is empty, so add some prices first.

`python run.py` starts Flask in debug mode. Use it for local development only.

### Environment variables

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Signs login sessions and CSRF tokens. Use a long random value. |
| `DATABASE_URL` | Optional. Defaults to a local SQLite file, `app.db`. |

Set these as system environment variables before starting the app. `config.py` is read before `.env` is loaded, so values placed only in `.env` do not apply to these two.

---

## Project Structure

```
├── run.py              # starts the server
├── config.py           # secret key and database settings
├── requirements.txt
├── migrations/         # database migrations
└── app/
    ├── __init__.py     # app, database, and login setup
    ├── routes.py       # page routes
    ├── models.py       # database models
    ├── forms.py        # forms, categories, locations
    ├── services/       # add price, search, optimizer, helpers
    ├── templates/      # Jinja2 pages
    └── static/         # CSS, JavaScript, images
```

### Database

```
products ──< product_stores >── stores
                   │
                   └──< price_history >── users
```

- `product_stores` holds the current price of a product in a store.
- `price_history` logs every price report and who submitted it.

---

## Team Workflow

- The database (`app.db`) is not in Git, so each member has a local copy.
- After `git pull`, run `flask --app run db upgrade`.
- After changing `models.py`, run `flask --app run db migrate -m "describe change"`, then upgrade, and commit the new file in `migrations/versions/`.

---

## Limitations and Future Work

- Prices come from the community and are not verified, so they may be wrong or outdated. There is no moderation yet.
- Product names are free text, so "Jasmine Rice 1kg" and "Jasmine Rice (1 kg)" become two products.
- There is no password reset.

### Future Development

- Receipt image upload that extracts product names, quantities, and prices
- Stronger data validation to keep community-submitted prices accurate
- More frequent price updates
- More products and stores across more locations
- Price per kg or liter, and ignoring old prices in the optimizer

This project is a foundation for a community-driven platform that makes price information accessible and helps people budget their groceries.

---

## Academic Note

Made for academic purposes in S-CSPC212 (Discrete Structures). Prices shown are community-submitted or sample data, not official market prices.
