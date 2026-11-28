---
name: stripe-setup
description: Use when someone wants to start taking money for an app, site or tool and is stuck in Stripe's sandbox, or doesn't have Stripe yet. Gets them out of test mode and taking real subscription payments the cheapest, fastest way, with keys kept safe, test purchases first, and upgrade prompts where their users hit a paid wall.
---

# Easy Stripe setup

Take someone from "I want to get paid" to real payments landing in their bank, usually in an afternoon. Cheapest route first, nothing they don't need, and they never paste a secret into the wrong place.

## Start here: ask three things, once

1. **What are you selling, and for how much?** Monthly plans, one-time, or both. Take the prices from their code or site if they exist. Never invent a price.
2. **Do you already have a Stripe login?** Most people do, for something else. Reuse it.
3. **Are you raising money in the next year?** This decides whether to incorporate now (see "Do I need a company?").

Then work. Don't ask again for what you can read from their code, site or Stripe dashboard.

## Do I need a company?

No, not to take payments. Stripe activates an **individual (sole proprietor)** account in about 10 minutes, free. Say so first; it is the answer most people need.

| Route | Rough cost | When |
|---|---|---|
| Sole proprietor | Free | Taking payments now. Switch the account to a company later. |
| Florida-style state LLC | About $125 | Want liability protection, not raising. |
| Stripe Atlas, Delaware C Corp | $500, then about $100 a year | Raising money within a year. |
| Delaware C Corp yourself | About $150 plus hours of paperwork | Only with a lawyer or templates you trust. The 83(b) deadline (30 days) is the costly mistake. |

Prices change; check before quoting. One question worth raising before anyone incorporates: if they have a day job, their employment agreement may claim what they build. Flag it once, then respect their answer.

## Steps

### 1. A Stripe account of its own
- Same login, new account: the account switcher (top left) → **Create** → **Create account**, named after the product. Keeps this product's customers, payouts and branding apart from anything else they run.
- Welcome questions, cheapest answers:
  - Website and a plain one-sentence description of what customers pay for.
  - **Untick Collect tax** for now (Stripe Tax charges per transaction; the free threshold monitoring comes later in activation).
  - **Pick what you need**, not Managed Payments (that adds about 3.5% per payment).

### 2. Out of the sandbox (activation)
- **Get your live account now.** If Stripe offers "reuse details from an existing account", pick the one already verified with their payout bank. No SSN or bank number gets typed again.
- **Business type:** individual / sole proprietor, unless they already have a company.
- **Products:** category Software (or theirs), and a description that names the price and that it's digital.
- **Support details:** keep the address; turn **off** showing their personal phone on receipts.
- **Statement descriptor:** their domain in capitals (BUILDINGWITHNEO.COM style). People who recognise the charge don't dispute it.
- **Fraud:** Radar Lite, included free.
- **Tax:** keep the product category with free monitoring; skip registrations until a threshold is near.
- **Climate:** No thanks, unless they want it.
- Read the summary back to them before **Agree and submit**.

### 3. Keys never ship in an app
A secret key inside a desktop, mobile or browser app can be pulled out by anyone. If the product runs on the customer's device, put a small relay in front of Stripe:

- **Cloudflare Worker + KV** (free at this size). It alone holds the secret key, set with `wrangler secret put`, which the person pastes into their own terminal.
- Each install keeps a random token; the relay stores it only as its SHA-256, which is also the Checkout Session's `client_reference_id`.
- Routes: `POST /checkout`, `POST /finish` (the browser came back), `GET /status`, `POST /portal`, `POST /webhook`, `POST /admin/setup` (behind an admin token).
- **Setup through the API, not by hand:** monthly prices found by `lookup_key` (no price ids pasted anywhere), a Customer Portal configuration (switch plans, update card, cancel at period end), and the webhook endpoint. The webhook's signing secret is only shown when the endpoint is created, so the relay creates it and keeps it.
- **Refuse a price mismatch:** if Stripe's amount differs from the price the app shows, Checkout doesn't open.
- **Return to the app:** Checkout's success URL goes back to the app (for a desktop app, its own localhost server), which calls `/finish`, so the plan turns on without waiting for a webhook. Only allow return URLs you expect.
- **Verify every webhook** (HMAC-SHA256 of `t.body`, five-minute window), then re-read the subscription from Stripe rather than trusting the event's order.
- A web app with its own server can skip the relay: the same routes live on that server.

### 4. Plans in the app
- **Active, trialing and past due** keep the plan; past due also shows "Your payment didn't go through · Update card".
- **Canceled, unpaid, incomplete** fall back to free.
- Check status on launch, after checkout, on each webhook, and every few hours.
- **Upgrade where the wall is:** when a free user hits a paid feature, show one row with one button ("Linear and Slack comes with Pro · Upgrade"), in the app's own card style. No banners.
- Keep one function that opens Checkout, so any screen (a plans sheet, a full upgrade page) can call it.

### 5. Test, then live
- Deploy a test relay with the test key and a live relay with the live key; development builds talk to test.
- Buy with Stripe's published test card, check the plan turns on, cancel in the Portal, check it turns off. Then flip the build to live.
- Write tests that run the relay against a pretend Stripe: checkout, finish, a signed webhook, a forged one refused, a second install refused.

## What the agent never does

- Type an SSN, a bank or card number, or a secret key into anything. The person pastes keys into their own terminal; the agent only opens the page where the key is.
- Put a live key in a file, a repo, a prompt or a log.
- Pay for anything, or accept terms, without the person's go.

## Done means

- The Stripe account says live, with payouts to their bank.
- A test purchase turned the plan on and a cancel turned it off.
- The person knows the two things left for them: restart or ship the app, and (later) move the account to a company if they form one.
