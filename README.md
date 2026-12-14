# Stocking

**Stock management for bars, cafés and restaurants.** Staff keep the bar's stock up to date from their phones; managers see what needs ordering before it runs out, send the order to the supplier in one tap, and know what actually arrived; owners see everything across their venues.

> The codebase is private while the product is in development. **Reviewers can get access on request**: contact me via [LinkedIn](https://www.linkedin.com/in/hadeel-abbas/) or open an issue in this repo.

**▶ Live demo: [stocking-bay.vercel.app](https://stocking-bay.vercel.app)** · log in as `owner@demo.test` or `worker@demo.test`, password `demo1234` (shared bar device PINs: Dana `1111`, Sami `2222`). The demo resets every night, with a supplier delivery waiting to be received.

🚧 **Status:** in active development, with beta testing agreed with 2 venues. Stages 1–5 of 7 are done: staff and roles, stock with shelf and storage, the end-of-shift count, orders to suppliers, the shift schedule with check-in, and receiving deliveries. Next are the events calendar and reports. Version 1 targets Israel and makes one venue work end to end first.

<img src="bar-stock.png" alt="Worker's bar screen with check-in and delivery notices" width="260"> <img src="update-amount.png" alt="Updating an amount, one line per bottle size" width="260"> <img src="bring-list.png" alt="End of shift: what to bring from storage" width="260">

<img src="orders.png" alt="Orders screen: one card per supplier, in cases, with WhatsApp" width="260"> <img src="receive-delivery.png" alt="Receiving a delivery: some arrived, a different brand came instead" width="260"> <img src="orders-alerts.png" alt="Manager alerts: missing items, no end-of-shift count" width="260">

<img src="schedule.png" alt="Weekly shift schedule" width="260">

---

## The problem

Bars track stock on paper or from memory. Items run out mid-shift, orders go out too late, deliveries arrive short and nobody notices, and owners can't see where the money goes. Stocking gives every venue one shared, up-to-date picture of its stock, tells managers what to order and when, and checks every delivery against the order.

## What works today

### Staff and access
- **Owner sign-up:** one step creates the owner, the business, its first venue and the venue's bar, in a single transaction.
- **Roles:** worker, manager and owner. Each role includes everything below it; workers and managers see only their assigned venues, owners see all of them.
- **Staff screen (owner):** invite by email with a role and venues; resend, cancel, change role or venues, deactivate. Nobody can change their own role, and the last owner can't be removed.
- **Invite emails** in English, Hebrew or Arabic (right to left for Hebrew and Arabic), as one-time links that expire after 7 days.
- **Shared bar device:** a tablet behind the bar shows the staff's names; a worker taps their name, enters a 4-digit PIN and stays unlocked for 10 minutes. Every change is logged under that person. 5 wrong PINs lock them for 5 minutes.

### Stock
- **Shelf and storage:** every bar has the shelf behind the bar and a storage room; an item's amount is the total of both.
- **Bottle sizes inside one item:** House vodka can hold 700 ml and 1 L bottles; amounts are counted per size, thresholds are set in litres.
- **Thresholds per day of the week**, e.g. 2 L Sunday–Wednesday and 4 L Thursday–Saturday.
- **Updating amounts** in ¼ steps for bottles and decimals for kg / L, with a reason: update, waste (broken, spilled, staff drink, free to a guest, expired), or correction (managers only).
- **An append-only change log:** who, when, old → new, and why. Reports will be built from it.
- **Item setup** (managers): name, type, how it's counted, sizes, shelf space, thresholds, target, supplier and order unit.

### End of shift
- **Count the shelf only** → a tick list of what to bring from storage (whole bottles that fit the shelf space; grey when storage is out) → save once → the order list.
- **One count per shift:** one person taps *I'm doing the count*, the others see who, a manager can release it. A shift that ends with no count alerts the managers.

### Orders
- **One card per supplier** with what's below today's threshold, in the supplier's units (short 5 bottles of gin → 1 case of 6), editable before sending.
- **Expected arrival** from each supplier's lead time and delivery days, and a warning below the supplier's minimum order.
- **Order text in Hebrew, Arabic or English:** WhatsApp in one tap, copy, or print. *Mark as sent* records the order, and its items aren't suggested again while it's open.

### Deliveries
- **Who's told:** the people on shift that day see it's coming; managers if nobody is on shift.
- **Receiving:** a photo of the delivery note is required. For each line: all arrived / some / missing / damaged, and the bottle size; a new size is added to the item. *A different brand came instead* goes into that item's stock, and the ordered item stays open.
- **Stock updates itself:** good bottles go into storage, logged as "delivery"; damaged ones don't. Whatever is still owed stays on the order and can arrive later.
- **Needs attention (managers):** missing, damaged or swapped items with the delivery note, *not arrived* reports, and orders still not in after the day's last shift. Set a new date, close the order, or dismiss.

### Shifts
- **Weekly schedule (managers):** add, change or delete shifts; 18:00–02:00 ends the next morning; *Copy last week* fills an empty week. Everyone affected by a change gets a notice.
- **My shifts (everyone):** upcoming shifts and who you work with; *Check in* from 30 minutes before the start, then a reminder that the count is due.
- **The business day ends when the last shift ends**, not at midnight: 01:00 on Saturday after a Friday night shift still uses Friday's thresholds.

## How it fits together

```mermaid
flowchart LR
    A[Worker counts<br/>the shelf] --> B[Bring list<br/>storage → shelf]
    B --> C{Below today's<br/>threshold?}
    C -- yes --> D[Orders screen<br/>per supplier, in cases]
    D --> E[Sent by WhatsApp<br/>expected date set]
    E --> F[Staff on shift<br/>receive it]
    F --> G[Good bottles<br/>into storage]
    F --> H{Short, damaged,<br/>other brand?}
    H -- yes --> I[Managers alerted<br/>rest stays on order]
```

### Roles

| Can… | Worker | Manager | Owner |
|---|:---:|:---:|:---:|
| See and update stock, do the end-of-shift count | ✓ | ✓ | ✓ |
| Check in, receive deliveries | ✓ | ✓ | ✓ |
| Correct mistakes, set up items, thresholds and suppliers, send orders | | ✓ | ✓ |
| Manage the shift schedule, see alerts | | ✓ | ✓ |
| Add staff and change their access, see all venues | | | ✓ |

## Tech stack

Next.js 15 (App Router, Server Actions) · TypeScript · PostgreSQL · Drizzle ORM · Tailwind CSS · Vitest · GitHub Actions · Docker · Vercel · Neon

## Deployment and CI

```
git push
  → GitHub Actions (every push):
      lint · type check · unit tests
      real Postgres: apply every migration, then load the demo data
      build the production Docker image
  → Vercel (pushes to main):
      apply migrations to Neon → build → go live
```

> The CI and deployment workflows live in the private repository. **The workflow files and their run history can be shared on request.**

- **CI:** three jobs run in parallel. A broken test, migration or Dockerfile shows as a red ✗ on the commit before it reaches the live site.
- **Continuous deployment:** Vercel builds every push to `main` and applies pending migrations to the Neon database first, so the schema and the code go live together.
- **Migrations that move data:** when bottle sizes moved inside items, the migration backfilled every existing row before tightening the constraints, and was tested on a copy of the demo database first.
- **Nightly demo reset:** a scheduled workflow reloads the demo data at 03:00 Israel time. The database address is a GitHub secret, never in the code.
- **Docker:** a three-stage build (install → build → run) that ships only Next.js's standalone server and runs it as a non-root user.
- **Testing:** 99 unit tests on the business rules run on every push.

## How receiving a delivery works

```
"Save delivery" → Server Action → check session → check the person works in this venue
  → check the photo (JPEG / PNG / WebP, size) and every line before anything is saved
  → one transaction: lock the order row → re-check what's still owed
      → save the delivery and its lines → add good bottles to storage (logged)
      → add any new bottle size → close the order if nothing is owed
      → raise an alert if anything is missing, damaged or swapped
```

## Design decisions

- **Permissions are checked on the server for every action**, never only by hiding buttons in the UI.
- **Row locking for concurrent work.** Two bartenders saving the same item are applied one after the other, and each log entry records the amount it actually replaced. Two people receiving the same delivery at once can't add it to stock twice. Role changes lock the business's memberships, so two owners can't demote each other at the same moment.
- **Consumption is derived, not entered:** previous amount + deliveries − current amount. Staff never type it, so it can't drift.
- **Storage is calculated, not counted:** it changes only through deliveries, moves to the shelf, waste and corrections. Moving bottles to the shelf doesn't change the total.
- **Order unit ≠ count unit.** Beer is ordered in cases of 24 but counted by the can; each item stores the conversion, and order lines freeze it at send time.
- **Time zones handled explicitly.** Shifts are stored as the times the manager typed and as real instants, so overnight shifts and Israel's summer/winter clock change work.
- **Some alerts are computed, not scheduled.** A late order or a shift with no count is worked out when a page loads, so nothing depends on a background timer.
- **Sessions, invites and PINs:** the browser or email holds a random token and the database stores only its SHA-256 hash; PINs are bcrypt-hashed. A leaked database row can't be used to log in.
- **Business rules are plain functions** (roles, amounts, thresholds, bring list, order quantities, delivery outcomes, shift times), unit-tested without a database.

## Roadmap

| Stage | Status |
|---|---|
| 1. Sign-up, login, roles, staff | ✅ |
| 2. Items, shelf and storage, end-of-shift count | ✅ |
| 3. Orders screen, suggested quantities, WhatsApp export | ✅ |
| 4. Weekly shift schedule + check-in | ✅ |
| 5. Deliveries: notices, confirmation, bottle sizes, missing/damaged alerts | ✅ |
| Shared bar device with PINs | ✅ |
| 6. Events calendar | ⬜ next |
| 7. Consumption and cost reports | ⬜ |
| Later | Several venues per business · AI order prediction · kitchen with shelf life · mobile app with push notifications |

---

Built by **Hadeel Abbas**, CS student at the University of Haifa.
