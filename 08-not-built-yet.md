# Not built yet

This system is new. Here's what's missing, roughly in order of what we think it's worth.

## Rules we know we need

**Rule 4, live.** The no-buy-box rule in [02-runner-rules.md](02-runner-rules.md) runs in log mode only. It hasn't written a price. Three parts of it are missing: a Discord notice when it holds after 3 cuts, a card for a bigger drop to Amazon's threshold, and anything for a listing with no good seller and no typed max (it stays at the cap until somebody types one). Strategies that don't compete against the buy box only are skipped.

**The dip guard.** Proposed after mistake 20 in [06-mistakes.md](06-mistakes.md), not built. Every finder and rule 4 would read 30 days of buy box history and hold when today's buy box is a fresh dip.

**A rule from the backtest.** [09-findings.md](09-findings.md) has an early result: who is priced under you and how fast the market sells says more about a sale than your gap to the lowest seller. No rule uses it yet.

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
- **Rule 2 on a real sellout.** The looser max is in the runner. When we last checked it hadn't fired.
- **Rule 4's numbers.** 96 hours, 90% feedback, 20 ratings, the 5% step to Amazon's threshold. Picked, never tuned.
- **Why a listing has no buy box.** Amazon doesn't say. Our causes in [09-findings.md](09-findings.md) are readings of the offer data.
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
