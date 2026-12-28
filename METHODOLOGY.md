# ProofBasket methodology

How [ProofBasket](https://proofbasket.com) chooses which discount codes to show, how it orders them, and how its
basket calculators work. This document describes the rules the live site applies; it changes in the same work
that changes a rule (see [CHANGELOG.md](CHANGELOG.md)).

ProofBasket covers online stores in the United Kingdom (GBP) and the United States (USD).

## 1. Where offers come from

- **Only official affiliate-network feeds.** Offers come from the APIs of the affiliate networks the site works
  with (Awin, Admitad). Nothing is scraped from stores or copied from other coupon sites.
- **Only programmes whose terms allow coupon sites.** Each store programme's terms are read before anything from
  it is published. A programme nobody has reviewed yet publishes nothing (deny by default).
- **Only codes issued to this site.** Codes made for another publisher (another coupon site, a cashback service,
  an influencer channel) are never shown, even when the network does not mark them exclusive.
- **Only offers written for shoppers, in English.** Network notes addressed to publishers ("earn up to 30%
  commission") and landing pages in other languages are dropped.
- **Expired offers are removed.** Start and end dates are shown when the network supplies them.
- **Commission never affects what is shown or in what order** (section 3).

## 2. Codes are not tested at checkout

ProofBasket does **not** test codes at a store's checkout. Every offer is labelled *Official partner offer ·
Checkout not tested*. A code supplied by the network can still fail for a particular basket because of conditions
the store did not publish. The site never claims a code "works" or shows a success rate.

### Reading the conditions

Conditions are read from the offer's own text (title, description, terms):

| Condition | How it is read |
|---|---|
| Discount | a percentage ("20% off"), a fixed amount ("£10 off"), free delivery, or "up to X%" (kept as "up to" even when the feed also gives a bare "50%") |
| Minimum spend | "on orders over £50", "min. spend $75", "orders $50 and up", "orders $15 get $3 off", "for order over 500€" |
| Who can use it | new customers only / all customers / not stated |
| Scope | whole store, a category, or specific products (including "$2 off for <model name>") |
| Sale items | excluded or not stated |

Rules that keep this honest:

- **Unknown is not "no restriction".** A condition the offer does not state stays *unknown*; such an offer is shown
  as "may apply" and is never picked as the winner of a calculation.
- **A percentage is a discount only when it says so.** "100% cotton", "100% satisfaction guarantee" or "11%
  commission" are not discounts; a literal 100% counts only as "100% off".
- **"Up to X%"** cannot be computed for a basket and is never ranked above an exact discount.
- **Money** is handled in whole minor units (pence, cents) and percentages in basis points, so totals do not drift.

## 3. Order of offers on a store page

See it on any store page, e.g. [all UK stores](https://proofbasket.com/en/gb/stores/) · [all US stores](https://proofbasket.com/en/us/stores/).

The first card ("Start here") shows the offer most shoppers can use. Offers are ordered by a score built only from
facts that matter to a shopper:

| Fact | Effect |
|---|---|
| Has a code to copy | + |
| Open to all customers | ++ (not stated: +) |
| Exact percentage off | + up to the size of the discount (capped) |
| Exact fixed amount off | ++ |
| Free delivery | + |
| "Up to X%" | small + |
| Whole store (sitewide) | ++ |
| Only some products or one category | − |
| Minimum spend required | small − |

Ties are broken by the newer offer first, then a stable identifier, so the order is the same every time.
**There is no weight for commission or for having a partner link.**

A visitor can switch the first card between *First order*, *Returning* and *Not sure*; offers for the other group
are listed separately rather than hidden.

### 3.1 Occasion pages (Valentine's Day)

Live: [UK](https://proofbasket.com/en/gb/deals/valentines/)

| Rule | Value |
|---|---|
| Stores | only stores reviewed as selling gifts (flowers, jewellery, perfume, cufflinks, fashion) |
| Offers | the store's end date is 14 February or later, or the store gave no end date (then the page says so) |
| Left out | offers named for another occasion (Christmas, weddings, Mother's Day …) |
| Offer shown for a store | the first one by the order in section 3 |
| Order of stores | stores with a code first, then by gift type and name |
| Delivery by the day | only the store's own words; otherwise "not given" |
| Open to search engines | 15 December – 14 February, with at least 5 such stores |

### 3.2 First-order codes on category pages

Live example: [US home & garden](https://proofbasket.com/en/us/deals/home/)

Only offers the store itself limits to new customers, with a stated percentage or money amount (no trials or data
boosts). One per store, chosen by the order in section 3; listed by percentage, then store name. The block appears
when at least 3 stores in the category have one. "Email sign-up needed" is shown when the offer says so.

## 4. Basket calculators

The calculators answer one question: **what will I actually pay for this basket?**

Common rules:

1. Every option is compared with **paying without any code** on the same basket.
2. Only known conditions are applied. No free delivery, new-customer status, tax treatment or stacking of several
   codes is assumed; one code per order by default.
3. Non-cash benefits (gifts, buy-one-get-one, cashback, trials) are not subtracted as instant savings.
4. If a required condition is unknown, the result is a **range**, not a winner.

### 4.1 Savings calculator (your basket, the store's current offers)

Live: [UK](https://proofbasket.com/en/gb/tools/cart-optimizer/) · [US](https://proofbasket.com/en/us/tools/cart-optimizer/)

Enter the basket total and delivery fee; for each current offer the calculator shows the total you would pay, which
options apply, which may apply, and which do not (and why), plus the no-code total.

### 4.2 Discount code or free delivery

Live: [UK](https://proofbasket.com/en/gb/tools/code-or-free-delivery/) · [US](https://proofbasket.com/en/us/tools/code-or-free-delivery/)

A free-delivery offer is worth exactly the delivery fee it removes, so against a percentage code:

`break-even basket = delivery fee ÷ percentage` — £4.99 ÷ 10% = **£49.90**

Below it free delivery saves more; above it the code does. This assumes delivery is still charged on that basket and
the code has no minimum spend. When the store's own free-delivery minimum is checked **after** the
discount, a code can drop the basket under that minimum and bring the delivery fee back.

### 4.3 Free-delivery threshold

Live: [UK](https://proofbasket.com/en/gb/tools/free-delivery-threshold/) · [US](https://proofbasket.com/en/us/tools/free-delivery-threshold/)

If the store gives free delivery above a minimum, the calculator checks whether a code keeps you above it. If it is
not stated whether the minimum is checked before or after the discount, both outcomes are shown as a range.

### 4.4 Percentage off vs fixed amount off

Live: [UK](https://proofbasket.com/en/gb/tools/percent-vs-fixed-discount/) · [US](https://proofbasket.com/en/us/tools/percent-vs-fixed-discount/)

A percentage beats a fixed amount once the basket is larger than *fixed ÷ percentage* (for example £10 off beats
15% off below £66.67). Minimum-spend conditions are applied before comparing.

Worked synthetic examples for every calculator are in [`examples/`](examples/). They are produced by the same engine
the site uses.

## 5. What this repository does not contain

No offers, codes, store data or tracking links from affiliate networks, and no source code. Network data stays on
the site under each network's terms; this repository documents the method.
