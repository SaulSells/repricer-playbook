# What the data showed

Findings from December 2026, on our FBM listings. The counts are left out on purpose, like everywhere in this playbook. What's here is the shape of each finding and how to get your own.

Some of this is early. Each section says what was tested and what wasn't.

## What SP-API gives you per offer

The listing-offers call the runner already makes for the ladder carries more than prices. Per offer:

- Whether the offer is featured (buy box eligible).
- The seller's feedback: percent positive and number of ratings.
- Shipping time: available now or on a future date, and the maximum hours to ship.
- Where it ships from, Prime status, and whether it holds the buy box.

The summary for the listing has the buy box prices (missing when there's no buy box), a competitive price threshold on some listings, the list price, the number of buy-box-eligible offers, and a suggested lower price.

That's enough to build rule 4's seller filter with no extra calls.

## Listings with no buy box

We counted our active FBM listings with no buy box. It was a big share, far more than we'd guessed, and it included listings with repricing on and off.

Amazon doesn't say why a buy box is gone. These causes are our reading of the offer data, biggest first:

1. Every featured offer was over Amazon's competitive price threshold.
2. No threshold was published, and every offer was far over the list price. We used 130% of list as the line. That line is our guess.
3. A few had an offer at the threshold and still no buy box.
4. A few we couldn't explain.

Two things made this harder to fix than "lower the price":

- On some listings the threshold was under our breakeven. Winning the buy box back there means selling at a loss.
- Many had a low seller that fails a quality test: backordered, low feedback, few ratings, or not featured.

**They still sell.** Over a year of our sales, listings sold on days with no buy box. The rate was lower than on days we held the buy box and higher than on days another seller held it. So a listing with no buy box sells slower, and it does keep selling while the price is sane.

The price history we had for those days was too coarse to say whether a match or a price just under does better there. Untested.

## A price at the cap gets the listing deactivated

Mistake 18 in [06-mistakes.md](06-mistakes.md). Listings with no buy box went to the strategy cap, far over the market, and Amazon deactivated them for a high price error a little over an hour later.

We don't know if the repricer brings a deactivated listing back by itself once the max is fixed. Untested.

## How much the cards covered

The owner looked at the Discord channel and said it felt like most listings were missing. The owner was right.

We counted every active listing by listed value and asked: does it have a waiting card, did a tap change it lately, did it sell lately, or none of these? The waiting cards covered a small slice of listed value. Most of the value had no card at all.

The reasons a listing had no card, biggest first:

1. No buy cost. Every finder skips these.
2. Idle for less than the 60-day limit.
3. Already at or under the lowest seller, and still not selling. Price isn't what's stopping those.
4. Repricing off, and switching it on wouldn't lower the price.
5. Repricing off and no other seller on the listing.
6. Market under breakeven.

**Do this early:** have every finder write its reason for each listing it leaves out, then total the reasons by listed value. A count of cards sent tells you nothing about what was skipped.

## Inactive listings, by Amazon's reason

The owner's guess was that our inactive listings were all high price errors. We pulled Amazon's reason for each one that still had quantity.

High price errors were the biggest group and well short of the whole list. The rest: no stock on hand, approval needed, closed, and a few with no reason given.

Inside the high-price group:

- Most were priced over every other seller on the listing.
- A few were priced inside the range of the other sellers. Sending the same price again may clear those. Untested.
- A few had no other seller at all.

So pull the reason before you fix anything. One guess for the whole list would have been wrong for a large part of it.

## The dip

Mistake 20 in [06-mistakes.md](06-mistakes.md). A price was cut to match a buy box that was under an hour old, after FBA sellers had sold out. The buy box had held far higher for over a month.

The proposed fix is a dip guard: read 30 days of buy box history before lowering any price. **It isn't built.** Its thresholds (8% under the usual level, under 3 days old) are guesses.

## An early backtest: what tells a sale day from an idle day

The owner asked for one rule that says when it's our turn to sell. Before building anything we tested which signal carries the information.

**Method.** One row per listing per day over a year. Each row is a sale day or an idle day. Score each signal by how well it separates the two (AUC, where 0.5 is a coin flip). Score the older half of the days and the newer half apart, so one lucky stretch can't carry a signal.

**Result, in order:**

| Signal | How it did |
|---|---|
| Our price against the lowest seller | Near a coin flip on both halves |
| How many sellers are priced under us | Better on both halves |
| Market sales a day, divided by (1 + sellers under us) | Best on both halves |

The gap to the lowest seller is what our rules and cards mostly read. It was the weakest of the 3.

Who is under you, and how fast the market sells, said more. That fits the gap rule: one lowball seller with 2 units barely changes your day.

**What failed:**

- **Days to the next sale.** We tried to turn the best signal into "expect a sale in N days". It wasn't calibrated. Our share of the market's sales was far under an equal split with the other sellers.
- **"Amazon is endless supply."** We assumed nothing sells while Amazon is priced under us. We sold in that spot at close to our normal rate.
- **Trusting an old price more than a new one.** Weighting a competitor's price by its age added nothing.

**Limits.** The data had only listings that are still active, so the fast sellers that sold out are missing. Keepa gave no unit counts per seller. Our own price in Keepa is stale between its visits.

This is one early pass. Nothing is built on it.

## One worked example

The item is disguised and the prices are made up. The shape is real.

The market for this item sold at the same steady rate whatever the buy box price was, across a wide price range. A lower price wasn't going to grow demand. The whole job was to be the seller who gets each sale.

We weren't. We sat tied with one seller and $1 over another:

| Seller | Landed price |
|---|---|
| Seller 1 | $40.00 |
| Us | $41.00 |
| Seller 2 | $41.00 |

Two market sales went by, and neither was ours.

The move, by hand:

- A typed max just under seller 1. With the buy box in hand, that max is the price.
- A typed min at $36.00 as a guard. Amazon had restocked this item at a very low price for an hour at a time. The min keeps the repricer from following a visit like that.

The margin floor sat well under both numbers. The owner had set a minimum margin and left everything over it to us.

The check is a few days out: our units against the market's sales since the change, and who was under us on the days we missed. If we get under half the market's sales, we find out who took the rest before touching the price again. **No result yet.**
