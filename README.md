# Sipariş Hattı — Real-time Restaurant Ordering System

🇹🇷 [Türkçe için tıklayın](README.tr.md)

Waiters take orders on their phones. Food goes straight to the **kitchen tablet**, drinks go to the **bar tablet**, and the waiter's phone buzzes the moment an order is ready. No paper tickets, no running back and forth.

> **Note:** This is a showcase repository. The source code is kept in a private repository.
> Screenshots, architecture and technical decisions are documented below.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/Python-3-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-WebSocket-009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

---

## Demo

| Waiter phone | Kitchen tablet | Admin panel |
|:---:|:---:|:---:|
| ![Waiter](screenshots/garson.png) | ![Kitchen](screenshots/mutfak.png) | ![Admin](screenshots/yonetici.png) |

<!-- Demo GIF: add screenshots/demo.gif -->

---

## The problem

In a busy restaurant, a waiter writes the order on paper, walks to the kitchen, then walks to the bar, then keeps checking whether the food is ready. Orders get lost, handwriting gets misread, and cancelled items still get cooked.

## The solution

| Role | What they see |
|---|---|
| **Waiter** | Table plan, menu, cart with item notes ("no sugar", "no ice"), their own orders in three tabs: *Active / Delivered / Cancelled* |
| **Kitchen** | Only food tickets, in three columns: *New / In progress / Ready*, with elapsed time and a loud alert for cancellations |
| **Bar** | Same screen, only drink tickets |
| **Admin** | Daily summary, menu and price editing, "sold out" toggle, table sections, staff accounts |

Each person only sees the screen for their own role. A waiter cannot open the kitchen, bar or admin screens, and this is enforced by the backend, not only hidden in the UI.

---

## Features

- **Automatic routing:** one order from the waiter is split into separate kitchen and bar tickets
- **Real-time updates over WebSocket:** new tickets appear on the kitchen screen in about 25 ms (measured on a local network)
- **Order lifecycle:** `new → in progress → ready → delivered`, with cancellation allowed before delivery
- **No lost orders:** if the connection drops, the client reconnects automatically and fetches anything it missed
- **No duplicate orders:** each order carries a client-generated ID, so a retried request never creates a second ticket
- **Role-based access:** separate accounts for waiters, kitchen, bar and admin; passwords stored as hashes (scrypt)
- **Configurable floor plan:** 100 tables in four sections (Front, Section 2, Section 3, Play Area); names and ranges editable by the admin
- **Kitchen history:** delivered and cancelled tickets from the last two hours, searchable by table number
- **Turkish interface**, built as a PWA: installs on a phone home screen, no app store needed

---

## Architecture

```mermaid
flowchart LR
    W[Waiter phone<br/>PWA] -- REST: send order --> API
    API[FastAPI backend] --> DB[(PostgreSQL)]
    API -- WebSocket: food tickets --> K[Kitchen tablet]
    API -- WebSocket: drink tickets --> B[Bar tablet]
    K -- status: ready --> API
    B -- status: ready --> API
    API -- WebSocket: ready alert --> W
    A[Admin panel] -- REST --> API
```

| Layer | Technology | Why |
|---|---|---|
| Backend | Python, FastAPI, SQLAlchemy | Fast to build, built-in WebSocket support, automatic API docs |
| Database | PostgreSQL 16 | Reliable under concurrent orders from several waiters |
| Real-time | WebSocket | Orders must reach the kitchen instantly, without polling |
| Frontend | Plain HTML, CSS, JavaScript (PWA) | No build step, runs on any phone or tablet browser |
| Deployment | Docker Compose | Same setup on a laptop and on a Linux server |
| Testing | pytest | Every endpoint and WebSocket flow is covered |

---

## Technical decisions

**Splitting orders by station.** Each menu category belongs to a station (kitchen or bar). When a waiter sends a mixed order, the backend creates one ticket per station, so each screen only shows what that team has to prepare.

**Price snapshot.** Each order item stores the product name and price at the time of ordering. If the admin changes a price later, old bills stay correct.

**Reliable delivery.** On connection, every screen first receives a full snapshot of its active tickets, then live updates. A screen that reconnects after a network drop is always in sync, and a late, out-of-order message cannot overwrite a newer ticket state.

**Security.** Access rules live in the backend: every REST and WebSocket request is checked against the logged-in account's role. Deleted or password-reset accounts have their open sessions closed immediately.

**Out of scope on purpose.** Payments, receipts and fiscal cash register integration are not handled. The bill is closed on the restaurant's existing register, which keeps the system free of tax-compliance requirements.

---

## Testing

- **78 automated tests** covering orders, status changes, permissions, WebSocket delivery, reconnection and duplicate protection
- Manual end-to-end test with phone, kitchen and bar screens side by side

---

## Roadmap

- [x] Backend: data model, REST API, order routing
- [x] Real-time WebSocket delivery with reconnection
- [x] Accounts, roles and permissions
- [ ] Final waiter, kitchen/bar and admin screens
- [ ] Deployment to a Linux server with HTTPS
- [ ] Pilot test in a real restaurant
- [ ] Native Android app for more reliable background notifications

---

## Contact

**Enes Çelik** · Computer Science student, Vistula University (Warsaw)

- GitHub: [@steelxan](https://github.com/steelxan)
- LinkedIn: https://pl.linkedin.com/in/enes-%C3%A7elik-87997a2a3

The source code is available on request.
