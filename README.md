# JavaScript Amazon Project

A front-end Amazon-style shopping site built with plain HTML, CSS, and JavaScript (ES modules). There's no build step and no framework. It's a learning project that covers DOM rendering, modules, `localStorage`, object-oriented JavaScript (classes, inheritance, polymorphism), HTTP requests to a backend, and unit testing with Jasmine.

## Features

- **Product grid** ([amazon.html](amazon.html)): renders products loaded from a backend, with ratings, prices, a quantity selector, and an "Add to Cart" button.
- **Checkout** ([checkout.html](checkout.html)): an order summary where you can change delivery options or delete items, plus a payment summary with shipping, tax, and the order total.
- **Delivery options**: free (7 days), $4.99 (3 days), or $9.99 (1 day). Delivery dates are calculated with [Day.js](https://day.js.org/).
- **Persistent cart**: the cart is saved to `localStorage`, so it survives page reloads.
- **Clothing size charts**: `Clothing` products extend the base `Product` class and add a size-chart link.
- **Orders and tracking pages** ([orders.html](orders.html), [tracking.html](tracking.html)): static layouts.

## Getting started

The scripts use ES modules (`<script type="module">`), so the pages must be served over HTTP. Opening the files directly with `file://` won't work.

1. Clone the repository.
2. Serve the project folder with a local web server. Two options:
   - **VS Code:** install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension, right-click `amazon.html`, and choose **Open with Live Server**.
   - **Command line:** run `npx serve .` or `python -m http.server`, then open `http://localhost:<port>/amazon.html`.
3. Make sure you're online. Product data is fetched from `https://supersimplebackend.dev/products`, and Day.js is loaded from unpkg.

To clear the cart, run `localStorage.removeItem('cart')` in the browser console. The cart then resets to its default items.

## Project structure

```
├── amazon.html            # Home page / product grid
├── checkout.html          # Checkout page
├── orders.html            # Orders page (static)
├── tracking.html          # Package tracking page (static)
├── backend/
│   └── products.json      # Local copy of the product data
├── data/
│   ├── products.js        # Product & Clothing classes, getProduct(), loadProducts()
│   ├── cart.js            # Cart state, localStorage persistence, cart actions
│   ├── cart-class.js      # Cart rewritten as a class (OOP practice)
│   ├── cart-oop.js        # Cart rewritten as an object (OOP practice)
│   ├── deliveryOptions.js # Delivery options and getDeliveryOption()
│   └── backend.practice.js# XMLHttpRequest practice
├── scripts/
│   ├── amazon.js          # Renders the product grid
│   ├── checkout.js        # Checkout entry point
│   ├── checkout/
│   │   ├── orderSummary.js
│   │   └── paymentSummary.js
│   └── utils/
│       └── money.js       # formatCurrency()
├── styles/                # Page-specific and shared CSS
├── images/                # Product images, icons, rating stars
└── tests/                 # Jasmine test suite
```

## How it works

- `loadProducts(callback)` in [data/products.js](data/products.js) fetches the product list with `XMLHttpRequest`, turns each item into a `Product` (or a `Clothing` item when `type === 'clothing'`), and then runs the callback that renders the page.
- [data/cart.js](data/cart.js) exports the `cart` array and the functions that change it (`addToCart`, `removeFromCart`, `updateDeliveryOption`). Each change is saved to `localStorage`.
- On the checkout page, `renderOrderSummary()` and `renderPaymentSummary()` re-render the page whenever the cart changes.
- Prices are stored as integer cents (`priceCents`) and formatted with `formatCurrency()` to avoid floating-point errors.

## Running tests

Tests use [Jasmine 5.1.1](https://jasmine.github.io/), which is included in `tests/lib/`.

1. Start a local server as described above.
2. Open `tests/tests.html` in the browser.

The test suite includes:

- [tests/utils/moneyTest.js](tests/utils/moneyTest.js): currency formatting
- [tests/data/cartTest.js](tests/data/cartTest.js): adding items to the cart (with mocked `localStorage`)
- [tests/checkout/orderSummaryTest.js](tests/checkout/orderSummaryTest.js): rendering the order summary and deleting items

There's also a framework-free version of the tests at `tests/tests-simple/tests.html`.

## Tech stack

- HTML5, CSS3, and vanilla JavaScript (ES modules)
- [Day.js](https://day.js.org/) for dates
- [Jasmine](https://jasmine.github.io/) for tests
- [SuperSimpleBackend](https://supersimplebackend.dev) for product data
