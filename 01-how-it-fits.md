# How it fits together

## The one idea

The repricer keeps making every price move. Our code sets 2 numbers per listing, the typed min and the typed max, and the repricer works inside them.

Our repricer matches the lowest competitor or the buy box, stops at the min and stops at the max. So a higher min means "stop chasing that seller", and a higher max means "you're free to climb".

This keeps the blast radius small. A bug in our code can set a bad min or max on a listing. It can't invent a price, and the repricer's own strategy floor still sits under everything.

One exception: on a listing with no buy box, the typed max can become the price. Runner rule 4 is built on that (see [02-runner-rules.md](02-runner-rules.md)).

## The parts

| Part | Runs | Writes to the repricer? |
|---|---|---|
| **Runner** | every 5 minutes | Yes, by itself: typed min and max only |
| **Floor finder** | once a day | No. It posts cards |
| **Switch-on finder** | on demand | No. It posts cards |
| **Shipping fill** | once a day | Yes when the price can't rise from it; otherwise a card |
| **Approval poller** | every 15 seconds | Yes, once per card, after your tap |

Two write paths exist. The runner writes by itself, inside narrow rules, and can always undo. Everything else goes through a card and your tap.

One more rule from the owner of our account: **nothing changes a listing's strategy by itself.** A strategy change is always a card.

## Where the data comes from

- **Offer ladder now:** SP-API, batched. Every seller's landed price (price plus shipping) on each of your listings. One batched call covers many listings, so a full read stays well inside the rate limits.
- **90 days of history:** Keepa, with per-offer history turned on. It costs about 8 tokens per ASIN, so only the floor finder uses it, once a day, on idle listings.
- **Listing settings:** the repricer. Min, max, strategy, repricing on or off, buy cost, shipping cost.
- **Buy cost and label prices:** your own records.

## Two words used in every file

**The ladder** is the list of other sellers on a listing, cheapest first, by landed price. Two details matter:

- Drop your own offer from it. Our first read left ours in, and the rules then priced against ourselves.
- Count each seller once, at their cheapest offer. A seller with an FBA offer and an FBM offer is one competitor. Their own higher offer isn't "seller 2".

**Typed** means a value a person (or our code) entered on the listing. A strategy also has its own min and max rules, like "floor at 20% margin". A typed value overrides the strategy's rule for that listing. Clearing the typed value hands control back to the strategy.

## One runner cycle

1. Read the ladder for every managed listing.
2. Run the rules on every listing with cached cost data. Most listings need nothing.
3. For the few with a change: read the live listing from the repricer, run the rules again on the live values, and write only when the change still stands and repricing is on.

Step 3 keeps the load on the repricer tiny, and it means every write is based on values read seconds ago.

Every write goes into a log with the value it replaced. That log is the undo record.

The runner is a dry run by default. It prints what it would write. A `--live` flag makes it write.
