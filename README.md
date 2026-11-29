<div align="center">

<a href="docs/media/demo-landing.mp4"><img src="docs/media/demo-landing.gif" alt="The dish.ly landing page at dishly.wyibe.com" width="100%" /></a>

<sub>The live site, <a href="https://dishly.wyibe.com">dishly.wyibe.com</a>. Click for the full-quality video.</sub>

# dish.ly

**The front-of-house platform for restaurants: the door, the floor and the table on one screen.**

Capital Youth Expo 2026 · Innovation Sprint · Track: Open Innovation

[![CI](https://github.com/ahmedmalik07/cye_hacks/actions/workflows/ci.yml/badge.svg)](https://github.com/ahmedmalik07/cye_hacks/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-0f172a?logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-1b2f73?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-btree__gist-1b2f73?logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-1b2f73?logo=typescript&logoColor=white)
![Tests](https://img.shields.io/badge/tests-62_unit_%2B_9_e2e-ea6a12)
![License: MIT](https://img.shields.io/badge/license-MIT-4a5468)

[**Live demo**](https://dishly.wyibe.com) · [Demo video](https://drive.google.com/file/d/1lti32jPSO1U7jK-d_qD-lGA0wDKEVz94/view?usp=sharing) · [Slides](https://docs.google.com/presentation/d/16CIKbwcezqtHYKfCHOJZj--CT4k0UAnX/edit?usp=sharing) · [Watch the demos](#see-it-in-action) · [Screenshots](#screens) · [How it works](docs/DESIGN.md) · [Run it locally](#run-it-locally)

**Demo login** for [dishly.wyibe.com/login](https://dishly.wyibe.com/login): `daniyalhero07@gmail.com` / `Puyapuya@123`

</div>

---

dish.ly is an operating system for restaurant front of
house. It shows the live room, takes bookings that can never clash, runs a
waiting list on the guest's own phone, learns how long tables take to turn,
and puts no-show tables back on sale by itself.

> **Nobody queues just to order.** A QR on every table; guests order and ask for the bill from their phone.<br/>
> **Less running for your waiters.** Orders, bill requests and waiter calls land on one board.<br/>
> **Never two parties for one table.** The database itself refuses a clash.<br/>
> **A no-show is a table back on sale.** Released after a grace period, offered to the waiting list.<br/>
> **The wait you quote is the wait they get.** Turn times learned from the restaurant's own meals.<br/>
> **Nothing for guests to download.** Booking, waiting list and ordering run in the phone's browser.

All code in this repository was written during the Innovation Sprint build
window (17 to 28 November 2026).

| | |
|---|---|
| **Live site** | https://dishly.wyibe.com |
| **Demo video (2 min)** | [Watch the demo (Google Drive)](https://drive.google.com/file/d/1lti32jPSO1U7jK-d_qD-lGA0wDKEVz94/view?usp=sharing) |
| **Slides** | [Pitch deck (Google Slides)](https://docs.google.com/presentation/d/16CIKbwcezqtHYKfCHOJZj--CT4k0UAnX/edit?usp=sharing) |
| **Try it** | Sign in at [dishly.wyibe.com/login](https://dishly.wyibe.com/login) with the [demo login below](#demo-credentials). |

## Contents

- [The problem](#the-problem)
- [See it in action](#see-it-in-action)
- [What dish.ly does](#what-dishly-does)
- [Screens](#screens)
- [How it fits together](#how-it-fits-together)
- [Demo credentials](#demo-credentials)
- [Run it locally](#run-it-locally)
- [Libraries, services and tools used](#libraries-services-and-tools-used-full-disclosure)

## The problem

Restaurants run front of house on disconnected tools: a booking app here, a
chat group for the waiting list, a POS that only knows about bills. None of
them knows the floor. The host can't see which tables are about to free up,
so families are told "45 minutes" and walk away. Two channels book the same
table. A family that doesn't show holds a table for an hour while walk-ins
are turned away.

## See it in action

Recorded from the live deployment at [dishly.wyibe.com](https://dishly.wyibe.com).
Click a clip for the full-quality MP4.

### Inside the restaurant

The owner's dashboard, then the POS terminal, the host's live floor, the
kitchen display, the menu and the table QR codes.

<a href="docs/media/demo-tour.mp4"><img src="docs/media/demo-tour.gif" alt="dish.ly app tour: dashboard, POS, host floor, kitchen, menu, table QR codes" width="100%" /></a>

## What dish.ly does

| For | What |
|---|---|
| The host at the door | One screen (`/floor`): the room drawn from above with every table's state, the night's bookings, the waiting list. Pick a guest, tap a table, seated. Walk-in in two taps. |
| Guests | Book online with a WhatsApp number, no account or app (`/r/{slug}/reserve`). Join the waiting list from a QR at the door and wait in the car (`/r/{slug}/waitlist`). A private link to confirm, run late or cancel. At the table, scan its QR to order, ask for the bill or call a waiter (`/t/{code}`). |
| The kitchen and floor staff | An orders board (`/orders`): new orders, preparing, served, and tables asking for the bill or a waiter. |
| The owner | Tables, menu, printable table QR codes, floor plan, hours and closures, pacing, the guest book (VIPs, allergies, visits, no-shows), and Insights: covers, turn times, no-shows, revenue recovered from released tables. |

What makes it more than a booking form:

<details open>
<summary><b>1. Double booking is impossible, not just unlikely.</b></summary>

Every table a booking holds is a time range in Postgres, guarded by an
exclusion constraint (`btree_gist`). Two guests confirming the last table at
the same moment: exactly one wins, the other is offered the next times. An
end-to-end test races five bookings for one table to prove it.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE "ReservationTable" ADD CONSTRAINT "ReservationTable_no_overlap"
  EXCLUDE USING gist ("tableId" WITH =, tsrange("blockStart", "blockEnd", '[)') WITH &&)
  WHERE ("active");
```
</details>

<details>
<summary><b>2. It learns your turn times.</b></summary>

From the restaurant's own finished meals it learns, per party size, how long
a table takes from seated, ordered, bill and paid. Each table gets an honest
"free around 9:10 (9:02 to 9:20)" with a confidence level, which tightens as
the meal moves along.
</details>

<details>
<summary><b>3. Allocation that thinks like a host.</b></summary>

Best-fit tables, keeps big tables for big parties, pushes tables together for
a family of nine, holds back a share for walk-ins, and respects kitchen
pacing per time slot.
</details>

<details>
<summary><b>4. No-shows go back on sale.</b></summary>

Reminder before, grace period after, then the table is released and offered
to the waiting list automatically.
</details>

<details>
<summary><b>5. WhatsApp-first.</b></summary>

Confirmations, reminders and "your table is ready" go through the WhatsApp
Cloud API when configured, or wait as one-tap `wa.me` messages the host sends
from their own phone (free, works on day one).
</details>

<details>
<summary><b>6. QR ordering that drives the floor.</b></summary>

A guest's first order marks the table occupied and "ordered"; asking for the
bill turns the tile to Bill; the kitchen marking orders served moves the table
to Eating; Paid with no typed total uses what was ordered. No staff typing, so
the turn-time estimates keep learning.
</details>

<details>
<summary><b>7. CCTV occupancy, never images.</b></summary>

An on-site camera box posts per-table occupancy counts (never images) with a
per-restaurant key the owner issues and can revoke. The host sees "the camera
has seen this table empty"; it can close a paid table by itself only if the
owner switches that on, and never seats anyone. `scripts/cctv-demo.ts` plays
the camera box for demos.
</details>

## Screens

All taken from the live site, [dishly.wyibe.com](https://dishly.wyibe.com).

<img src="docs/media/landing.png" alt="dish.ly landing page: The operating system for every kitchen" width="100%" />

<table>
  <tr>
    <td width="50%"><img src="docs/media/app-dashboard.png" alt="Owner dashboard" /><br /><b>Owner dashboard.</b> Revenue, open requests, tables calling a waiter or asking for the bill, and active orders.</td>
    <td width="50%"><img src="docs/media/app-pos.png" alt="POS terminal" /><br /><b>POS terminal.</b> Dine-in, takeaway and delivery, with the shift, drawer and tax on one screen.</td>
  </tr>
  <tr>
    <td><img src="docs/media/app-host-floor.png" alt="Host screen" /><br /><b>Host screen.</b> The room drawn live: every table's state, bookings, walk-ins and the waiting list.</td>
    <td><img src="docs/media/app-menu.png" alt="Menu" /><br /><b>Menu.</b> Categories, deals and dishes with photos. Changes reach guests on their next scan.</td>
  </tr>
  <tr>
    <td><img src="docs/media/app-table-qr.png" alt="Table QR codes" /><br /><b>Table QR codes.</b> One code per table, printed and stuck on the table. That's the whole set-up.</td>
    <td><img src="docs/media/app-setup.png" alt="Restaurant setup" /><br /><b>Set-up.</b> Restaurant details, menu and table links, ready for a first service.</td>
  </tr>
  <tr>
    <td><img src="docs/media/app-reservations.png" alt="Reservations" /><br /><b>Reservations.</b> The next 14 days of bookings, with the booking and waiting-list links to share.</td>
    <td><img src="docs/media/pricing.png" alt="Pricing" /><br /><b>Pricing.</b> One monthly price per restaurant, not per till.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><img src="docs/media/phone-landing.png" alt="dish.ly on a phone" /><br /><sub>Landing page on a phone</sub></td>
    <td width="33%"><img src="docs/media/phone-waiter.png" alt="Waiter board on a phone" /><br /><sub>Waiter board: calls, bill requests and orders to serve</sub></td>
    <td width="34%"><img src="docs/media/phone-pricing.png" alt="Pricing on a phone" /><br /><sub>Pricing</sub></td>
  </tr>
</table>

## How it fits together

```mermaid
flowchart LR
  subgraph Guests["Guest's phone"]
    R["/r/slug/reserve<br/>Book a table"]
    W["/r/slug/waitlist<br/>Waiting list"]
    T["/t/code<br/>Order at the table"]
  end
  subgraph Staff["Restaurant"]
    F["/floor<br/>Host stand"]
    O["/orders<br/>Kitchen board"]
    A["/admin<br/>Owner set-up and insights"]
  end
  E["Engine<br/>allocate · policy · predict<br/>waitlist · sweep"]
  DB[("PostgreSQL<br/>no-overlap constraint")]
  WA["WhatsApp<br/>Cloud API or wa.me"]
  CAM["On-site camera box<br/>counts only"]

  R & W & T --> E
  F & O & A --> E
  E <--> DB
  E --> WA
  CAM -- "occupancy key" --> E
  E -. "live revision" .-> F & O
```

The full design: [`docs/DESIGN.md`](docs/DESIGN.md) (engine, algorithm, data
model, limits) and [`docs/HOST_SCREEN.md`](docs/HOST_SCREEN.md) (the host screen).

## Demo credentials

Sign in to the live site at **[dishly.wyibe.com/login](https://dishly.wyibe.com/login)**:

| Email | Password |
|---|---|
| `daniyalhero07@gmail.com` | `Puyapuya@123` |

## Run it locally

Needs Node 20+ and Postgres 14+ with the `btree_gist` extension (it ships
with standard Postgres, Neon, Supabase and Render).

```bash
npm ci
cp .env.example .env            # set DATABASE_URL; AUTH_SECRET for production
npx prisma migrate deploy       # creates tables and the no-overlap constraint
npm run db:seed                 # demo restaurant, staff, history, tonight
npm run dev                     # http://localhost:3000
```

## Tests

```bash
npm test                        # 62 unit tests: allocation, estimates, policy, room projection
npm run typecheck && npm run lint
```

End-to-end (Playwright, against a running server and a local test database):

```bash
createdb dishly_test
DATABASE_URL=postgresql://postgres@127.0.0.1:5432/dishly_test npx prisma migrate deploy
npm run build
AUTH_SECRET=$(openssl rand -hex 32) DATABASE_URL=postgresql://postgres@127.0.0.1:5432/dishly_test npx next start -p 3100 &
E2E_DATABASE_URL=postgresql://postgres@127.0.0.1:5432/dishly_test npm run test:e2e
```

The nine e2e tests cover: seating a booking, a walk-in and a pushed-together
group; closed days, pacing and the 360 px phone layout; dragging a waiting
family onto a table and playing the night forward; five guests racing for
one table; a table's full cycle by hand; staff sign-in and role checks; security (401s, cross-site writes refused, CSP); a guest ordering by QR and the floor following; the CCTV feed and its key.
GitHub Actions runs all of it on every push (`.github/workflows/ci.yml`).

## Deploy

Render (web service) + Neon (Postgres), both free tiers. Step by step in
[`docs/DEPLOY.md`](docs/DEPLOY.md); `render.yaml` is the blueprint.

## Project layout

```
prisma/schema.prisma            data model
prisma/migrations/              SQL, including the exclusion constraint
prisma/seed.ts                  demo restaurant
src/lib/reservations/           the engine: allocate, policy, predict, floorState,
                                waitlist, service, sweep, messages, insights, project
src/lib/{auth,jobs,bus}.ts      staff sign-in, job queue, live revision
src/components/host/            host screen: room, timeline, lists, booking panel
src/components/floor/           table dialogs and tiles
src/components/reserve/         guest booking, manage booking, waiting list
src/components/admin/           tables, floor plan editor, rules, guest book
src/app/                        pages and API routes
tests/e2e/                      Playwright
```

## Libraries, services and tools used (full disclosure)

Every external library, API and service, as the rules require.

**Runtime libraries (npm)**

| Package | Version | License | Used for |
|---|---|---|---|
| qrcode | 1.5.4 | MIT | Drawing the printable table QR codes |
| next | 16.4.6 | MIT | Web framework: pages, API routes, server rendering |
| react, react-dom | 19.2.4 | MIT | UI |
| @prisma/client, prisma | 6.19.3 | Apache-2.0 | Database client, schema and migrations |
| zod | 4.6.6 | MIT | Validating every API request body |
| swr | 2.4.2 | MIT | Client-side data fetching and refresh |
| bcryptjs | 3.0.3 | BSD-3-Clause | Hashing staff passwords |
| nanoid | 5.1.16 | MIT | Booking codes and manage-link tokens |
| lucide-react | 0.460.0 | ISC | Icons |
| three | 0.181.2 | MIT | The 3D restaurant on the landing page (WebGL rendering, lighting, post-processing) |
| @react-three/fiber | 9.8.2 | MIT | Drawing the three.js scene from React components |
| clsx, tailwind-merge | 2.1.1, 3.6.0 | MIT | Joining CSS class names |

**Development and test tools**

| Package | Version | License | Used for |
|---|---|---|---|
| tailwindcss, @tailwindcss/postcss | 4.3.2 | MIT | Styling |
| typescript | 5.9.3 | Apache-2.0 | Types |
| vitest | 4.1.12 | MIT | Unit tests |
| @playwright/test | 1.63.0 | Apache-2.0 | End-to-end browser tests |
| eslint, eslint-config-next | 9.39.4, 16.4.6 | MIT | Linting |
| tsx | 4.23.0 | MIT | Running the seed script |
| @types/node, @types/react, @types/react-dom, @types/three | | MIT | Type definitions |

**Database features:** PostgreSQL with the `btree_gist` extension (part of
standard PostgreSQL contrib) for the no-overlap exclusion constraint.

**External APIs (optional, off by default)**

| API | Used for | Without it |
|---|---|---|
| WhatsApp Cloud API (Meta, `graph.facebook.com`) | Sending booking confirmations, reminders and table-ready messages | Messages queue on the host screen as `wa.me` links staff send from their own WhatsApp |

No other third-party API is called. No analytics, no tracking, no AI model
API at runtime: the turn-time estimates are plain statistics (percentiles)
computed from the restaurant's own data.

**Hosting (for the live demo):** Render (web service) and Neon (Postgres).

**Fonts and assets:** Inter (SIL Open Font License), self-hosted at build time
through `next/font`, so the browser never calls Google; icons from Lucide; the
logo is drawn in SVG in `src/components/Brand.tsx`. The 3D restaurant on the
landing page (`src/components/landing/`) is built in code from primitive
shapes and canvas-drawn textures: no 3D model files, no stock images, nothing
loaded from another site. The
screenshots and clips in `docs/media/` were recorded with Playwright from the
live deployment at dishly.wyibe.com.

**AI assistance:** AI coding assistants (Claude Code) were used while
building, as the rules allow.

## License

MIT
