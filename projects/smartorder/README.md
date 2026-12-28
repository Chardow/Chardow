# SmartOrder

*QR ordering and payment for restaurants, bars and beach venues.*

![SmartOrder](images/01-cover.png)

## The idea in 24 seconds
![Animation: guests scan a code, share an order, the kitchen cooks and the waiter serves](images/animation.gif)

*[Watch as video (MP4)](images/animation.mp4)*

## The problem
At peak hours guests wait: for a waiter to come, to take the order, to bring the bill. Tables turn over slowly, orders passed on by voice or on paper get mixed up, and nobody has time to ask "another drink?".

## The solution
Every table has a QR code. Guests scan it with their phone camera, with **no app and no sign-up**, then browse a menu with photos, order and ask for the bill. The order goes straight to the kitchen and bar, and the waiter sees which table needs what.

## What it does
- **For guests:** one shared order per table, live status from "Received" to "Ready", and a menu in Bulgarian and English.
- **For the kitchen and bar:** a clear screen of what to prepare. A dish that runs out disappears from the menu with one tap.
- **For waiters:** the tables that need attention come first.
- **For the owner:** menu, tables and the day's revenue in one place.

## The real screens

| The guest orders | The guest follows the order |
|:---:|:---:|
| <img src="images/02-guest-order.png" width="240" alt="Menu and shared order on a guest's phone"> | <img src="images/03-guest-status.png" width="240" alt="Order status on a guest's phone"> |

| The kitchen | The waiter |
|:---:|:---:|
| ![Kitchen screen](images/04-kitchen.png) | ![Waiter's view of the tables](images/05-waiter.png) |

*Sample data, interface in Bulgarian.*

## What I learned
- **Many people tap at once.** Early tests passed, but a review showed that simultaneous taps could open two bills for one table. Making a shared table reliable took more work than making it look good.
- **The biggest obstacle was legal, not technical.** Bulgarian rules on fiscal receipts shape how a venue can take online payments. So the product starts with a simpler mode: guests pay at the venue and get the receipt from its own till.
- **Showing four roles at once is hard.** I built a demo that puts the guest, kitchen, waiter and owner side by side, so the whole idea is clear in a minute.

## Built with
Next.js, React, TypeScript, Tailwind CSS, Prisma.

## Status
**Working MVP**, tested with sample data. Next: a legal review and a pilot in one venue.

An interactive demo exists, and I present it in person.

## My role
Idea, product decisions, market and regulatory research, testing and acceptance: me. Development was done with a team of AI agents (Claude Code) under my direction.

[← All projects](../../README.md)
