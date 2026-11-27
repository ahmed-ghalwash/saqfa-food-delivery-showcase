# Saqfa - Food Delivery

Food delivery that celebrates Egyptian street food and local restaurants.

Full-stack concept application: a **React 18** single-page client, a **PHP 8 REST API**
(framework-free, PDO with prepared statements) and a **MySQL** database.

## Features

- Restaurant discovery with cuisine and text filters
- Per-restaurant menus grouped by category with a live cart
- Server-side order pricing: dish prices are always read from the database, never from the request
- Order status timeline (placed to delivered) backed by an event table
- Free delivery threshold and per-restaurant minimum order enforced in the API

## Interface

The client ships a hand-written motion layer - CSS keyframes plus a few small React
helpers, no animation library: staged entrances with per-card stagger, hover lift and
cover zoom, numbers that count up, charts that draw themselves, an animated seat map and
boarding pass, confetti only on real success states, and shimmering skeletons while a
request is in flight. All of it switches off under `prefers-reduced-motion: reduce`.

## Tech stack

| Layer | Tech |
| --- | --- |
| Front end | React 18, Vite, React Router |
| Back end | PHP 8.1+, PDO (native prepared statements), PHP sessions |
| Database | MySQL 8 (InnoDB, foreign keys, transactions) |

## Screenshots

| Screen | Desktop | Mobile |
| --- | --- | --- |
| Restaurant discovery feed | ![discover](screenshots/discover.png) | ![discover mobile](screenshots/discover-mobile.png) |
| Restaurant menu with cart | ![menu](screenshots/menu.png) | ![menu mobile](screenshots/menu-mobile.png) |
| Checkout summary | ![checkout](screenshots/checkout.png) | ![checkout mobile](screenshots/checkout-mobile.png) |
| Live order tracking timeline | ![tracking](screenshots/tracking.png) | ![tracking mobile](screenshots/tracking-mobile.png) |

## Engineering

- **API test suite:** 19 end-to-end tests (64 assertions) that start the real PHP front controller and drive it over HTTP: registration and sessions, validation, ownership checks, server-side order totals, the delivery-fee rule, minimum order, price snapshots, order privacy and cancellation. They run against SQLite so no database server is needed; real MySQL is covered by the smoke test below.
- **Docker Compose:** MySQL 8.4, the PHP API and nginx serving the React client start with one command.
- **CI (GitHub Actions):** PHP lint and tests on PHP 8.3, the client production build, and a Docker smoke test that boots the whole stack and checks health, registration and the session endpoint against real MySQL.
- **Endpoints added in this round:** `POST /api/orders/{id}/cancel` (owner only, only before the kitchen starts, timeline event written atomically) and `GET /api/health`.

## Source code

The full source code for this project - the React client, the PHP REST API, and the
database schema with seed data - is kept in a **private repository**.

It is available on request: reach out through my
[GitHub profile](https://github.com/ahmed-ghalwash) and I will be happy to share it.
