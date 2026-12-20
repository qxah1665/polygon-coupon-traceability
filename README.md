# Polygon.io coupon code: what's still traceable, where the "Partner Code" field hides, and what to do if it's gone (full plan and credit table)

Three discount codes for Polygon.io have a paper trail: **OCONNELL10**, **QUANTGALORE** and **ALPHAV**, all worth **10%**. The newest was published in April 2025. The company now trades as Massive, and pages published under the new name say there is no code to enter at checkout, so the first thing worth checking is whether the checkout you land on still has a field for one.

Below you'll find each code with its catch, the exact label and location of the field, why the 35%-off pages don't survive inspection, the annual-billing questions that have no published answers, and a full plan-and-credit table for MarketData.app if a 10% discount isn't enough to settle the decision.

> **Quick pick:** MarketData.app's Free Forever tier is **$0**, with 100 credits a day, one year of history, delayed quotes and real-time SmartMid midpoint prices through both Sheets and the API, no exchange entitlements needed. Real-time OPRA options and unlimited history start at the Trader tier. Quant is **$125/mo** and Prime **$250/mo**, and those two bill monthly only.
>
> 👉 [See MarketData.app's current plan prices and credit limits](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## MarketData.app's five plans, and the credit limits that actually throttle you

Every plan uses the same API with different depths of access. Two numbers decide most of it: your daily credit allowance, and on the high-volume tiers, your per-minute allowance. A single request usually costs one credit; if you ask for several tickers in one call, each ticker costs one.

| Plan | Credits | History | Data access | Price | Sign up |
| --- | --- | --- | --- | --- | --- |
| Free Forever | 100/day, no per-minute cap | 1 year | Delayed stocks and options, standard endpoints only | $0 | [Start free](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Starter | 10,000/day | 5 years | Real-time stocks for non-professionals, options 15 minutes delayed, premium endpoints | Monthly subscription | [Choose Starter](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Trader | 100,000/day | Unlimited | Real-time stocks and real-time OPRA options, premium endpoints | Monthly subscription | [Choose Trader](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Quant | No daily cap, 10,000/minute | Unlimited | Real-time options, custom endpoints, Sheets add-on, 7-day support | **$125/mo** | [Choose Quant](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Prime | No daily cap, 100,000/minute | Unlimited | Same as Quant with ten times the per-minute credits | **$250/mo** | [Choose Prime](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Six things in the documentation matter more than the headline numbers:

- **API stock quotes are 15-minute delayed on every plan**, Quant and Prime included. Real-time stock pricing arrives as SmartMid midpoint quotes and in Sheets, for users who qualify as non-professionals.
- **Free Forever only reaches standard endpoints.** Premium endpoints and spreadsheet formulas that pull reference data are locked there.
- **Daily windows reset at 9:30 AM Eastern**, the NYSE opening bell. Quant and Prime switch to per-minute windows instead.
- **A request larger than your remaining balance still goes through.** Your balance then goes negative and further calls are blocked until the window resets.
- **Option chains bill per symbol.** The full SPX chain runs past 20,000 symbols, so filter by strike and expiration rather than pulling everything.
- **One IP address per account.** Shared logins and redistribution aren't allowed, and all five standard plans are licensed for internal use only.

That last point decides more projects than price does. If anyone other than you will see the data, you need a separate commercial tier with public display rights.

👉 [Compare the internal-use plans and their licence terms](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The three 10% codes, and the catch attached to each

All three take the same 10% off. What separates them is how the discount is delivered and what you have to do to qualify.

| Code | Discount | Where it's documented | The catch |
| --- | --- | --- | --- |
| OCONNELL10 | 10% off all products | Affiliate page by Ryan O'Connell, CFA. April 2025, with an earlier version from December 2024 | Auto-fills only if you arrive through the author's partner link. Entering it yourself means finding the right field |
| QUANTGALORE | 10% off data subscriptions | Quant Galore blog, October 2023 | The author states he receives no commission. The page now says the research has moved to Alphanume Research, so it isn't maintained |
| ALPHAV | **Lifetime** 10% | Alpha Vantage's official Excel add-in documentation, undated | Requires signing up with the email address on your Alpha Vantage account |

### The field is called Partner Code, and it sits in the checkout sidebar

Every walkthrough of this process describes the same path:

1. Open Pricing from the main menu.
2. Pick a product tab: Stocks, Options, Indices or Currencies.
3. Choose monthly or annual billing, then the plan, then that plan's Sign Up button.
4. A checkout sidebar opens. The field you want is labelled **Partner Code**.
5. Type the code and click **Apply**. The discount shows immediately.
6. Finish with payment details.

The field isn't on the pricing page, and it isn't called "promo code" or "coupon". If you scan the page for those words you'll scroll straight past it. That single naming choice explains most of the "code didn't work" complaints you'll find attached to these codes.

There's a bigger question now. The walkthroughs date from December 2024 and April 2025. A page published under the Massive name states that there is no code to enter at checkout, and that startup discounts on commercial plans are arranged through sales instead. Either the self-serve field was removed in the rebrand, or it only appears on some plan types. Testing costs nothing: reach the checkout sidebar and look.

### ALPHAV is the only one with a stated duration, and a hard prerequisite

Alpha Vantage's own documentation offers its users a **lifetime 10% discount** on the subscription, unlocked by registering with the email on your Alpha Vantage account and entering ALPHAV on the subscription page. Use a different email and expect it not to apply. Of the three, this is the only one where a vendor's documentation says the discount outlasts the first invoice, which makes it the strongest option if you already use Alpha Vantage for anything.

The same documentation covers the add-in functions that call the data, and notes that every timestamp going in or out is treated as UTC with no local-timezone conversion. If you're pulling tick data into a spreadsheet, that's the detail that decides whether your timestamps line up.

## Why the 35% and 20% headlines don't survive a click

One page ranking for this query in December 2026 advertises "35% Off" and "6 Promo Codes" in its title, "4 coupon codes" in the body, and "6 working promo codes" in its FAQ. Every discount column in its table reads "Deal". The best code is 20OFF in one paragraph and VALENTINE in the FAQ. The page also describes the company as a mid-size website development tool competing with HostGator and DeleteMe. Those claims can't all be true, and most of them can't be true at once.

The pattern worth remembering: a percentage in a headline with no matching code in the table. If a page can't put the code and the discount in the same row, it doesn't have one.

Student and military discounts appear in aggregator FAQs with no eligibility rules and no code attached. Treat them as unconfirmed until you see terms published by the vendor itself.

## Annual billing and the code are two separate discounts, and their interaction isn't documented

Switching to annual billing gets you an additional discount on the monthly rate. Its size isn't published, and three related questions have no published answers either:

- Whether a Partner Code stacks with the annual discount.
- Whether the code applies to the first invoice only, or to every renewal.
- What the renewal price is once a promotional rate ends.

Anyone who answers those definitively is guessing. If the difference matters at your spend level, ask support in writing before you pay, and keep the reply.

## What the incumbent's published prices look like now

Third-party comparisons updated in late 2026 list these options plans under the Massive name: Options Basic at **$0** with 5 API calls a minute and 2 years of history, Options Starter at **$29/mo**, Options Developer at **$79/mo**, and Options Advanced at **$199/mo**. Freshness climbs with price, from end-of-day on Basic to 15-minute delayed on Starter and Developer, to real-time on Advanced.

The constraint that kills more projects than price: each of those plans is marked individual use, and once anyone else can see the data you need a business plan priced through sales and not published. MarketData.app draws the licence line in the same place, with the standard tiers licensed for internal use and a separate commercial tier for public display.

## Which plan, depending on what you're actually building

- **Testing whether the API fits your stack:** Free Forever. 100 credits a day, one year of history, real-time midpoint prices included. It answers the compatibility question for nothing.
- **A personal dashboard needing live stock quotes:** Starter. 10,000 daily credits, 5 years of history, options still delayed 15 minutes.
- **Options work that needs live quotes and Greeks:** Trader. Real-time OPRA, 100,000 daily credits, unlimited history.
- **Full-chain pulls or intraday scans across many symbols:** Quant at $125/mo. 10,000 credits per minute, the Sheets add-on and weekend support included.
- **Ten times that throughput:** Prime at $250/mo. Nothing else changes except the per-minute ceiling.
- **Showing the data to anyone else:** none of the standard plans at either vendor. You need a commercial licence, and that conversation starts with sales rather than a coupon field.

Two things to confirm before you pay, whichever route you take. First, whether a Partner Code field actually appears at checkout on the plan you picked, since the rebrand may have removed it. Second, whether annual billing and a code can be combined, because a 10% code that blocks an unpublished annual discount may be the worse of the two.

If you haven't committed to anything yet, the free tier settles more in an afternoon than another hour of coupon hunting will.

👉 [Open a Free Forever account and test the endpoints before paying](https://www.marketdata.app/marketdata/aff/go/frvpsa)
