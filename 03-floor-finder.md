# The floor finder

Once a day, this looks at listings that haven't sold and asks one question: **what is the highest floor that could have competed on a fair share of the last 90 days?**

It never writes to the repricer. It posts a card, and your tap applies it (see [04-approval-loop.md](04-approval-loop.md)).

"Competed" here means our definition: matched the lowest seller. Plenty of sellers price over the buy box and still sell, through the regional buy box, faster shipping and more. If that's you, swap in your own definition and keep the method.

## What it replaced

Our first version walked a ladder of tiers by age. 60 days with no sale: drop from a 20% margin floor to 10%. 120 days: drop to breakeven. It picked the tier that reached today's lowest price.

The owner rejected its first cards, and the price history backed that up.

- One card proposed a deep cut to reach a low price that had only just appeared. The listing's floor sat a few cents over a price Amazon came back to again and again. A trim of a few cents was the real fix.
- Another listing had been priced level with Amazon for months with few buy box days in its history. Idle days said nothing about the floor.

The owner's words: "move product when needed at a profit. We can go to a loss or breakeven when necessary but most of the time that's not needed."

## Which listings get looked at

All of these must hold:

- FBM, in stock, repricing on, on a margin-based strategy.
- The repricer has a buy cost for it.
- No sale for 60 days or more.
- The market sells. Keepa's sales rank drops show units moving for somebody.
- Your price is over the lowest other seller right now.
- Your floor is the thing holding it there. A floor that already fits under the market gets no card.

## Finding the floor

Pull 90 days of Keepa per-offer history for the ASIN. Build one row per day:

```
(your landed price, lowest other seller's landed price, is that seller Amazon, who held the buy box)
```

For each day, work out the **ceiling**: the highest price that would have competed that day.

- Lowest other seller is a third party: a match with them.
- Lowest other seller is Amazon: **8% under** Amazon (our starting value, see below).
- No other seller that day: no ceiling. Any price competed.

Then pick the highest floor, at or over breakeven, that is at or under the ceiling on **30% or more** of the days.

A made-up example. Floor today is $52.00, breakeven is $41.00.

| Days (of 90) | Ceiling |
|---|---|
| 30 | about $47.50 |
| 40 | about $44.00 |
| 20 | about $39.00 |

A floor of $47.50 competes on 30 days, 33% of the window. The card proposes $47.50, a $4.50 trim. The old version would have gone to breakeven to reach the $39 days.

**When the market is falling**, use only the newest 30 days. We call it falling when the usual low price of the newest 30 days is 7% or more under the oldest 30 days.

## Competing with Amazon

You can win sales with Amazon on the listing. We have, many times.

Two things are worth knowing before you set a number.

**The buy box is regional.** Amazon can show one buyer Amazon's offer and show another buyer yours, depending on where they are and how fast each offer gets there. An FBM seller often wins the buyers close to them while Amazon holds the rest.

**History tools see one buy box.** Keepa records the buy box from a single vantage point. A day it logs as "Amazon held it" can still be a day you won buyers in your region. So buy box history undercounts what you won against Amazon, and your own sales are the better record.

What our history did show: against Amazon, the distance under mattered more than it does against another third-party seller. A price level with Amazon showed up in the buy box less often than one a few percent under, and the share kept climbing to the 6 to 10% band.

So the floor finder treats Amazon differently. A day counts as "could have competed" at 8% under Amazon, where a match is enough against anyone else. That 8% is a cautious setting for deciding when to lower a floor. A price closer to Amazon can still sell.

Set your own number from 2 sources:

1. Your Keepa history, one row per listing per day, as a table:

| Your price against Amazon | Days you held the buy box |
|---|---|
| Tied | ? |
| 1 to 3% under | ? |
| 3 to 6% under | ? |
| 6 to 10% under | ? |
| 10 to 20% under | ? |

2. Your sales on days Amazon was on the listing, at each of those distances. This catches the regional wins the table misses.

We haven't done step 2 yet. It's the first thing we'd check before trusting the 8%.

## When there's no card

Each of these is counted in the daily log line and gets no card:

- Already priced at or under the lowest seller.
- The floor already fits (it would have competed on 30% of days as it is).
- No buy cost in the repricer.
- The market isn't selling.
- The market is up 15% or more on the year, and the cut would be over 3%. Waiting is the better move.
- Profit at the new floor would be under 3%.
- Only a floor under breakeven would compete.

Two hard limits: no card proposes a floor over the lowest other seller, and none goes under breakeven.

There's no "move back up" card. We had one, and it proposed a floor over Amazon.

## What the card does

It types a new min. It moves the listing to a lower-margin strategy only when the current strategy's own floor is over the new min, because then the typed min alone wouldn't take effect.

The title scales with the size of the change: "Trim the floor", "Lower the floor", "Cut the floor".

One ask per listing per month. The once-only key is `<listing id>:floor:<YYYY-MM>`.

## The gap-release card

Runner rule 1 holds a listing over a lone lowball. Sometimes the lowball never leaves.

When we checked our idle listings that the runner held on a gap floor, most of the gaps were nearly as old as the 90-day window. A seller who has been at that price for 3 months is the market.

So the floor finder also reads gap-held listings. **When seller 1 has been at or under today's low on 30 or more of the last 90 days** (with 3% slack), it sends a "Release the gap floor" card.

On your tap:

1. The approval writes back the min from before the runner raised it, and the max where the runner raised that too.
2. The runner reads the approvals record at the start of every cycle. An applied gap-release card under 30 days old means **paused**: rule 1 stays off for that listing and its gap memory is dropped.
3. While the card is mid-write, the runner skips that listing completely. A failed write then finds the runner's memory as it was.

After 30 days rule 1 can fire again on that listing.

Where the floor under the gap floor is also too high, the same card lowers it.

## Timing trap

Some repricers raise every listing to its max for a few minutes on a schedule (see [07-aura-notes.md](07-aura-notes.md)). Run the floor finder inside one of those windows and every listing looks overpriced. Schedule it away from them.
