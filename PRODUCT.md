# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Hungry people in Óbuda (Budapest III. kerület), the nearby part of the XIII. kerület, and Üröm who want food delivered or want to know whether the place is open right now. A big share of them come at odd hours: late night, early morning, after a shift. They're usually on a phone, deciding fast, and comparing against the delivery apps they already use.

A second audience is the restaurant's owner. This site is a pitch: a redesign built to show to Pizza Paradicsom and win the job. It isn't their live site yet, so it has to convince the owner that it represents the real restaurant better than what they have now.

## Product Purpose

Let a visitor browse the full menu, build an order and place it directly with the restaurant, without going through a third-party delivery app. Success for the visitor is a finished order with no doubt about price, delivery fee or delivery area. Success for the pitch is the owner recognising their own restaurant in it and wanting it.

## Positioning

Óbuda's non-stop pizzeria. The restaurant is open 0–24, every day, from a wooden pavilion on Vörösvári út 13, near Flórián tér. "Hajnali kettőkor is van pizza" (there's pizza at 2 a.m. too). It's more than a pizzeria: pizza in three sizes alongside soups, fried dishes, főzelék, home-style mains, cold platters and desserts.

## Operating Context

- Restaurant (eat-in) open 0–24. Online ordering runs 10:00–21:45 daily. The two schedules differ and the site must keep them apart.
- Delivery: III. kerület and part of the XIII. kerület 400 Ft, Üröm 700 Ft, about 70 minutes.
- Cold platters (4 and 6 person) and sandwiches need 24 hours' pre-order; a whole Nutella cheesecake needs 72 hours.
- Payment: cash, bank card, SZÉP card (K&H, MKB, OTP).
- Phone orders: +36 20 430 1010, +36 30 430 1010, +36 70 430 1010. Email: info@pizzaparadicsom.hu.
- Pizzas come in three sizes: 22, 30 and 45 cm.
- Menu items list allergens.

## Capabilities and Constraints

- Static site, no build step: a single `index.html` with an in-page template, a small renderer handling `{{...}}`, `<sc-for>` and `<sc-if>`, and the menu data in a `MENU` array. Hosted on GitHub Pages; `noindex` while it's a prototype.
- Language: Hungarian (`lang="hu"`). All customer-facing copy is Hungarian.
- Menu browsing with categories, sorting (popularity, rating, price, name) and a cart with subtotal, delivery fee and total.
- Checkout is meant to happen on this site (direct ordering, no hand-off to a delivery app). The backend doesn't exist yet. Open decisions: order submission, payment processing for online card payment, delivery-address validation against the zones, and how the restaurant receives orders.
- Legal pages (ÁSZF, Adatvédelem) are linked but not written.

## Brand Commitments

- Name: Pizza Paradicsom. Descriptor used on the site: "Pizzéria és házias konyha".
- Facebook: https://www.facebook.com/pizzaparadicsom/
- The non-stop, always-lit identity ("Ahol sosem kapcsolják le a villanyt") and the chalkboard in the dining room are real features of the place.

## Evidence on Hand

- Dish photos (`*.webp`, plus `cut-*.webp` cut-outs) taken from the restaurant's old ordering page (m.ehenhalok.hu), upscaled and cropped square.
- Photos of the place: `hely-belso.webp` (interior), `hely-este.webp` (pavilion at night), `hely-hero-pizza.webp`; hero images `hero-desktop.jpg`, `hero-mobile.jpg`, `hero-pizza.jpg`.
- Guest photos: `g-*.webp`.
- Ratings, confirmed real by the user: 4.4 from more than 4,100 Google reviews, and 92% average satisfaction from 3,600+ guest reviews (a different source). Keep each figure tied to its own source; don't merge or round them into one claim.
- Quoted reviews on the page are real.
- No press, awards or owner quotes are on hand. Don't invent them.

## Product Principles

1. Opening hours are the headline fact. Never let "0–24 restaurant" and "10:00–21:45 online ordering" blur together.
2. Price certainty before commitment: size, delivery fee and zone are visible before checkout, not discovered during it.
3. Phone-first. Most orders start on a phone, often late at night; the path to an order is short and works one-handed.
4. It has to be recognisably this restaurant (the pavilion, the chalkboard, the real dishes), not a generic pizzeria template.
5. Only real facts. Ratings, reviews and photos come from the restaurant and its guests.

## Accessibility & Inclusion

No product-specific standard was set. The current build already uses ARIA labels, live regions and a modal cart; future work should keep those working.
