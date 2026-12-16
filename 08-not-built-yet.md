# Not built yet

This system is new. Here's what's missing, roughly in order of what we think it's worth.

## Rules we know we need

**The looser sellout max in the runner.** [02-runner-rules.md](02-runner-rules.md) describes rule 2 as taking the typed max off after a sellout. Our runner still raises the max only as far as the next seller. The change is queued.

**Buy costs for listings that have none.** The biggest gap. Every finder skips a listing with no cost, and those listings sit at the strategy's automatic max.

**A runner rule for listings tied with Amazon.** The floor fits, so the floor finder sends no card, and the repricer sits right at Amazon's price. A rule could type a max further under Amazon to win more of the buy box. It lowers a price by itself, so it needs the owner's yes on the design first.

**Something for listings where the market is under breakeven.** They get no card today, only a count in the log. They need a digest: the 1-year trend per item, because a falling market means the loss grows every month you wait.

**An age limit inside rule 1.** The gap-release card fixes old gaps after the fact. The rule could check the gap's age before it fires.

**A current-events check.** Every card says "current events: not checked". The check would search for a new model, a recall, a discontinuation or a retail sale, and write the dated finding on the card.

**Another channel for dead markets.** Where the market sees 2 or fewer sales in 90 days, or the listing is one variation in a big variation family, price isn't the lever. Those belong on another channel or in a bundle. No card says so yet.

## Known bugs

A few listings get rewritten by the runner every cycle. The write is the same value each time, so it's harmless, but it means the memory and the repricer disagree about something. Not found yet.

## Things we haven't measured

- **Sales against Amazon by region.** Buy box history shows one location. We know we win regional buy boxes against Amazon and haven't counted how often, or at what price.
- **The 10% gap threshold.** Picked, never tuned.
- **The 30% reach.** Same.
- **What the scheduled raise costs** on listings that never hold the buy box. They spend part of every day priced at max.
- **The expected price on a card.** It's "match the lowest seller". The repricer decides the real one, and we haven't compared them across cards.
- **Whether approved floor changes produce sales.** The first cards are too recent to judge. The plan is to read each approved listing's sales 14 days after the tap.

## Things that are thin

- The shipping estimates for items we never shipped come from a snapshot of old labels. It doesn't refresh.
- The approval tests run against a fake Discord. The live path was proven by hand, once per card type.
- Polling SP-API every 5 minutes works for us. Amazon has a push queue for offer changes that would be faster and cheaper; we haven't tried it.
- Listings with repricing off, or with no floor at all in the repricer, get no floor card.

If you build any of these, we'd like to hear how it went.
