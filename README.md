# Vantage — Mobility AdTech Prototype

A **clickable, front-end-only prototype** of the Mobility AdTech & Audience Attribution
Platform, built to pitch the concept to a prospective client. Nothing is wired to a real
backend — every number is illustrative demo data — but it *looks and clicks* like a finished
product.

> "Vantage" is a placeholder product name. Swap it (and the brand colours) for the client's
> preferred name in seconds — search the file for `Vantage`.

---

## How to open it

**Option A — just open the file (simplest):**
Double-click `index.html`. It opens in your default browser. *Requires an internet connection*
the first time (it pulls React, Tailwind and the fonts from a CDN).

**Option B — share a link with the client:**
Drag the `prototype` folder onto **https://app.netlify.com/drop** → you get an instant public
URL you can text/email. (Or use GitHub Pages, Vercel, or any static host.)

**Option C — run locally on a port:**
```bash
cd prototype
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## What's inside

A top-centre **role switcher** flips between the three audiences:

| Role | Screens |
|------|---------|
| **Advertiser** (web) | Overview command-centre · Campaigns list → Campaign detail · **Live Map & impression heatmap** · Analytics & Attribution · Create-Campaign wizard |
| **Driver** (mobile)  | Live tracking · Campaign activation · Earnings + dynamic-pay breakdown · Trip history (inside a phone frame) |
| **Admin / Ops**      | Fleet roster · Fraud / anomaly queue (with visual cheat-pattern sketches) · Payout ledger |

Everything is clickable: filter campaigns, drill into one, toggle map layers, scrub the
time-of-day slider, select a vehicle, run the Create-Campaign wizard, verify a driver,
clear a fraud flag, process payouts, cash out as a driver, and more.

---

## Presenting to the client

Click the **▶ GUIDED PITCH** button (bottom-left). It opens a coach panel that walks you
through a **10-step pitch script** — what to *say* and what to *click* on each screen — and
auto-navigates the app for you as you press **Next**. Just talk over it.

The story it tells:
1. Splash — "every street is now a measurable medium."
2. Advertiser overview — the headline numbers are *defensible*, not a media-seller's guess.
3. Live map — the thing no billboard can do: watch the city's attention in real time.
4. Campaign detail — where the attention actually happened.
5. Attribution — quality over raw reach; optimise like digital.
6. Driver app — the incentive is wired to the advertiser's goal.
7. Fraud console — you never pay for fake impressions.
8. Payout ledger — the trust layer / flywheel.
9. Four cities — already live, room to scale.
10. Close — own the network before someone else builds it.

---

## Good to know
- **Front-end prototype only.** No login, no database, no real GPS. Refresh resets all state.
- **Phone & desktop.** Fully responsive — opens cleanly on a phone (the Driver view is a phone mock); richest on a laptop/monitor.
- Demo data (Abuja-flagship, all-Naira, real Nigerian advertiser brands (Abuja · Lagos · Port Harcourt · Kano)) lives in the
  `demo-data` script block at the top of `index.html` if you want to tweak any numbers.
