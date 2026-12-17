# The runner rules

These run every 5 minutes with no approval. Each one sets a typed min or a typed max, remembers the value it replaced, and puts that value back when the reason is gone.

Rules 1 to 3 only ever move a price **up**. Rule 4 can set a lower price, on one kind of listing: no buy box, and the repricer has parked the price at its max. Anything that lowers a floor is still a card (see [03-floor-finder.md](03-floor-finder.md)).

Rules 1 to 3 are live. Rule 4 runs in log mode and hasn't written a price yet.

## Rule 1: the gap

**When:** the cheapest other seller is 10% or more under the next seller, and that cheapest seller isn't Amazon.

**Do:** raise the typed min to seller 2's price. The repricer stops chasing seller 1.

**Why:** a lone low seller sells out. The market is the next offers. On the listing that taught us this, one sale at the higher price earned many times what a sale at the floor did.

A made-up example. Your breakeven is $40.00.

| Seller | Landed price |
|---|---|
| Seller 1 | $41.95 |
| Seller 2 | $48.99 |
| Seller 3 | $49.99 |

Seller 1 is 14% under seller 2. Without the rule the repricer matches $41.95 and you earn $1.95 a unit. With the rule the min becomes $48.99, seller 1 sells their few units, and you earn $8.99.

**Skip the rule when:**

- Seller 1 is Amazon. Amazon doesn't sell out.
- The new floor would sit under the strategy's own floor. The strategy already holds the price higher.
- The new floor wouldn't cover cost and fees.
- Your typed max is already under seller 1. You capped that listing low on purpose and there's nothing to chase.

**The max moves with it.** When the new min is over the typed max, raise the max too and keep the same distance between them as before.

**Release:** when the gap closes (seller 1 leaves, or seller 2 comes down), put back the min and max that were there before the rule fired. The repricer then competes down to the strategy floor again.

The 10% is our number. It hasn't been tuned.

One known weakness: a "gap" that has been there for 3 months is the market. See the gap-release card in [03-floor-finder.md](03-floor-finder.md).

## Rule 2: the sellout

**When:** your price was held under a typed max by cheap sellers, and those sellers have left the ladder.

**Do:** take the typed max off, so the strategy's own cap becomes the ceiling. The repricer can climb.

**Release:** when a seller comes back at or under the old cheap price, put the typed max back.

Keep a typed max in 2 cases, raised well clear of the next seller:

- The strategy's cap is under the old typed max. Clearing the max there would cut the price.
- The strategy has no cap rule. The typed max is then the only ceiling.

**Why the max isn't tied to the next seller.** Our first version raised the max only as far as whoever was now cheapest. That did nothing useful. The repricer already matches that seller by itself, and a max pinned to them caps you again the moment they raise their price or leave.

One thing to weigh: the max is also where the price goes when no other seller is left, and where it jumps in a scheduled raise window (see [07-aura-notes.md](07-aura-notes.md)). A looser max makes that jump bigger.

The runner has run this version since mid-December 2026. When we last checked it hadn't fired on a real sellout, so it has passed its tests and is unproven live.

This rule needs memory. To know a seller left, the runner has to remember who was on the ladder last cycle and at what price.

## Rule 3: the Amazon sellout

The same as rule 2, flagged separately when the seller who left is Amazon. It gets its own label in the log because it's the biggest single price event a listing has: Amazon out of stock usually means the buy box price jumps.

## Rule 4: no buy box

**Status: log mode only as of 2026-12-17.** It has passed its rule tests and cycle tests. It hasn't written a live price. Read this section as a design we haven't proven.

**The problem.** Amazon sometimes shows no buy box on a listing, most often, by our reading, because it judges every offer too expensive. A strategy that competes against the buy box only has nothing left to price against, so it falls back to its "no competition" setting. On our strategies that setting was "use the max price".

So each of those listings sat at its max. Where a person had typed a max, that was the price. Where no max was typed, the price went to the strategy's cap, which can be far over the market.

A price parked at the cap does damage fast. See mistake 18 in [06-mistakes.md](06-mistakes.md).

**The lever.** With no buy box on a buy-box-only strategy, the typed max is the price. The runner can set the price by typing a max, and the strategy stays as it is.

**When:** Amazon's offer summary has no buy box price for the listing, repricing is on, the strategy competes against the buy box only, and the repricer has a buy cost and a floor for it.

**Do:** type a max that matches the lowest **good** seller.

A good seller passes all of these:

- The offer is featured (eligible for the buy box).
- It's in stock now. A backorder or a future ship date fails.
- It ships in 96 hours or less.
- The seller has 90% or better feedback from 20 or more ratings. Amazon passes without the feedback test.

**Why filter.** On a listing with no buy box, the cheapest offer is often one a buyer won't pick: backordered, or from a seller with 3 ratings. Many of our no-buy-box listings had a low seller like that. Price against them and you give money away to beat an offer that was never going to get the sale.

A made-up example. Your floor is $30.00 and the strategy cap has the price parked at $95.00.

| Seller | Landed price | Good? |
|---|---|---|
| Seller 1 | $31.00 | No: 3 ratings |
| Seller 2 | $38.50 | No: backordered |
| Seller 3 | $44.00 | Yes |
| Seller 4 | $45.50 | Yes |

The rule types a max of $44.00. Sellers 1 and 2 are ignored.

**The gap among good sellers.** Rule 1's test runs again here, on the good sellers only. When the lowest good seller is 10% or more under the next good seller and isn't Amazon, the max matches the next one.

**The floor.** The max never goes under the floor: the typed min if there is one, else the strategy's own floor. When the good sellers are all under the floor, the max sits at the floor.

**Amazon's threshold.** Amazon's offer summary sometimes carries a competitive price threshold. At or under it, the buy box can come back. The rule goes 1 cent under that threshold by itself only when that price is at or over the floor and within 5% of the target. A bigger drop to win the buy box back is the owner's call. That would be a card, and the card isn't built.

**The 1% band.** The rule rewrites the max only when the target has moved more than 1%. Smaller moves are left alone, so the runner doesn't write to the repricer every cycle.

**The hold after 3 cuts.** When one seller has made the rule cut 3 times inside 24 hours, it stops following that seller and holds. Two bots walking each other down is the thing this stops. Today the hold only prints a log line. A Discord notice for it isn't built.

**Release.** When the buy box has been back for 2 cycles in a row, the max that was typed before comes back (or the max is cleared, if there was none). We wait 2 cycles because a buy box can flicker.

**Hands off.** When a person changes the max the rule typed, the rule leaves that listing alone until the buy box has come back once. The owner's number wins.

**Rules 1 to 3 stand down** on a listing rule 4 runs. They give back whatever they hold first. Without this, a sellout could clear the max and send the price to the cap.

**Skip the rule when:**

- No seller passes the filter. Know what this means: a listing with no good seller and no typed max stays at the cap. Somebody has to type a max on it by hand.
- The repricer has no buy cost or no floor for the listing.
- Repricing is off.
- The strategy doesn't compete against the buy box only. A lowest-offer strategy already prices against the lowest seller with no buy box, and the typed max isn't the price there.

**Read the buy box from Amazon.** Use the offer summary from SP-API. The repricer keeps its own "has a buy box" flag, and ours was stale on one listing.

**Log mode before live.** The rule has a switch file with 3 modes (off, log, live) and a list of listings it may act on. In log mode it writes one line per no-buy-box listing per cycle with the max it would type, and writes nothing to the repricer.

Our plan is 24 hours of log, then a read of 2 things: how often each target moves by more than 1% in a day, and whether any target is under a floor. If that's clean, it goes live on a handful of listings, and we read each price back after one cycle.

Log mode has already paid for itself. It caught a stale cost cache before any write (mistake 19).

The numbers here (96 hours, 90%, 20 ratings, 5%, 3 cuts, 2 cycles) are ours and untuned.

## How the rules remember

Each listing has a small record that carries across cycles:

```
seen              who was on the ladder last cycle: {seller: {landed price, is Amazon}}
gap_min_set       rule 1 raised the min
gap_baseline_min  the typed min before rule 1 first raised it
gap_max_raised    rule 1 also raised the max
gap_band          the distance between min and max to keep
sellout_max_set   rule 2 or 3 raised or cleared the max
sellout_gone      the sellers whose leaving triggered it, and their old prices
orig_max          the typed max before either rule first raised it
nobb_max_set      rule 4 typed the max
nobb_max          the value rule 4 typed
nobb_orig_max     the typed max before rule 4
nobb_bb           cycles the buy box has been back
nobb_cuts         the time and the seller behind each cut, for the 3-cut hold
nobb_hands_off    a person changed rule 4's max; wait for the buy box
```

**A flag has exactly one meaning: "the repricer holds a value this runner wrote."**

That sentence is the design. Here is how to keep it true:

1. The rule function is pure. It takes the listing, the ladder and the record, and returns what it wants written. It does no network calls.
2. The cycle gives it a **copy** of the record.
3. The cycle keeps the copy only in 2 cases: the rules wanted no change, or the write went through.

A failed write, a dry run, a listing with repricing off: the copy is thrown away and the record stays as it was.

Our first version got this wrong. It ran the rules once as a trial, and the trial flipped the flags. By the time the real pass ran, the record already said "released", so the release was never written to the repricer. Listings sat on floors the runner believed it had removed.

**Two rules share the max.** Rule 1 and rule 2 can both raise it. So `orig_max` is recorded once, before the first raise by either rule, and the max goes back to it only when neither rule still holds it.

Rule 4 keeps its own record of the max, and rules 1 to 3 are off while it runs, so it never shares.

## Test it twice

You need 2 test files, and a rule change has to pass both.

- **Rule tests** call the pure function with made-up ladders and check what it wants written.
- **Cycle tests** run whole cycles against a fake repricer: a raise, a release, a restore, a failed write, a paused listing, an old record format.

The rule tests can't see a write that never happens. The bug above passed every rule test. The cycle tests caught it the day we wrote them.
