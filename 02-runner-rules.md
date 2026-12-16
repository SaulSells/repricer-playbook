# The 3 runner rules

These run every 5 minutes with no approval. Each one raises a typed min or loosens a typed max, remembers the value it replaced, and puts that value back when the reason is gone.

All 3 only ever move a price **up**. Anything that lowers a floor is a card (see [03-floor-finder.md](03-floor-finder.md)).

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

Our runner still runs the first version. The looser rule above is the design we're moving it to.

This rule needs memory. To know a seller left, the runner has to remember who was on the ladder last cycle and at what price.

## Rule 3: the Amazon sellout

The same as rule 2, flagged separately when the seller who left is Amazon. It gets its own label in the log because it's the biggest single price event a listing has: Amazon out of stock usually means the buy box price jumps.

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
```

**A flag has exactly one meaning: "the repricer holds a value this runner wrote."**

That sentence is the design. Here is how to keep it true:

1. The rule function is pure. It takes the listing, the ladder and the record, and returns what it wants written. It does no network calls.
2. The cycle gives it a **copy** of the record.
3. The cycle keeps the copy only in 2 cases: the rules wanted no change, or the write went through.

A failed write, a dry run, a listing with repricing off: the copy is thrown away and the record stays as it was.

Our first version got this wrong. It ran the rules once as a trial, and the trial flipped the flags. By the time the real pass ran, the record already said "released", so the release was never written to the repricer. Listings sat on floors the runner believed it had removed.

**Two rules share the max.** Rule 1 and rule 2 can both raise it. So `orig_max` is recorded once, before the first raise by either rule, and the max goes back to it only when neither rule still holds it.

## Test it twice

You need 2 test files, and a rule change has to pass both.

- **Rule tests** call the pure function with made-up ladders and check what it wants written.
- **Cycle tests** run whole cycles against a fake repricer: a raise, a release, a restore, a failed write, a paused listing, an old record format.

The rule tests can't see a write that never happens. The bug above passed every rule test. The cycle tests caught it the day we wrote them.
