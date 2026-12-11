# FlavorFlow: clickable walkthrough

A clickable walkthrough of **FlavorFlow**, a Django food-ordering web app with an AI dish assistant and Razorpay payments.

- **Live app:** https://ankithh.pythonanywhere.com/
- **Walkthrough:** https://flavorflow-walkthrough.vercel.app/ *(update this once deployed)*

The walkthrough puts every screen of the app inside a phone frame you can click through. A side panel lets you jump to any screen, switch between the customer and the admin, and choose whether sign-in and payment succeed or fail. For each screen, a short note explains why it works the way it does and which Django code powers it.

> Restaurants, people and orders in the walkthrough are examples. Nothing you type leaves the page and no money moves.

---

## What FlavorFlow does

### For customers
- **Sign up and sign in:** passwords are hashed, the username "admin" is reserved, and a failed sign-in never reveals which accounts exist.
- **Browse restaurants:** each with its cuisine and rating.
- **Menu search and filters:** search by name or description, filter veg or non-veg, set a price range, and sort by price.
- **FlavorBot, the AI dish assistant:** describe a craving or a budget ("veg under ₹200") and get up to three dishes from that menu.
- **Cart:** add dishes, change quantities, remove items or clear the cart.
- **Checkout and payment:** pay through Razorpay (UPI, cards, netbanking).
- **My orders:** paid orders, newest first, with the prices paid at the time.

### For the restaurant admin
- Add, update and delete restaurants.
- Add dishes to a restaurant's menu, each with a price, description, picture and vegetarian flag.

---

## How it's built

| Area | Details |
|---|---|
| Backend | Python, Django (function-based views), SQLite |
| Access control | Session-based roles (`customer` / `admin`) with `@customer_required` and `@admin_required` decorators; customers can open only their own pages; `session.cycle_key()` on sign-in |
| Payments | Razorpay orders created in paise; server-side recalculation of the total with `Decimal`; payment signature verification; `select_for_update()` inside `transaction.atomic()` so an order is marked paid only once |
| Orders | `Order` and `OrderItem` store each item's name and unit price at purchase, so later menu edits don't change past orders |
| AI assistant | Google Gemini with a JSON response schema; only menu data is sent (no customer details); dish ids are checked against the database and prices come from Django; 5 questions per minute per session |
| Frontend | Django templates, HTML and CSS |
| Hosting | PythonAnywhere (app), Vercel (walkthrough) |

---

## Screens in the walkthrough

| Group | Screens |
|---|---|
| Getting in | Welcome · Create account · Sign in |
| Ordering | Restaurants · Menu: search and filters · Menu: nothing matches · FlavorBot · Cart · Cart: empty |
| Paying | Checkout · Payment · Order placed · Payment failed · My orders |
| Restaurant admin | Admin dashboard · Add restaurant · Show restaurants · Update restaurant info · Update menu |

**Try this:** sign in as `admin`, add a restaurant and a dish, then switch to **Ankith** in the side panel. The new restaurant shows up on the customer side straight away.

Demo usernames: `ankith` (customer) and `admin` (restaurant admin). In the walkthrough, any password works.

---

## Running the walkthrough

It's a single static `index.html` with no dependencies and no build step.

- **Locally:** open `index.html` in a browser.
- **On Vercel:** import this repository at [vercel.com/new](https://vercel.com/new) and deploy with the default settings (no framework, no build command).

---

## Note on the walkthrough

In the walkthrough, FlavorBot's replies are scripted and the payment step is simulated, so it works without API keys. The live app calls Google Gemini and Razorpay for real.