# Mistakes, and the rule each one produced

All of these happened while we built it. Numbers are made up where they'd identify a listing; the shape of each mistake is real.

## Money mistakes

### 1. Turned repricing on with no max

Hand-priced listings with repricing off. We turned it on and kept the strategy. The strategy capped at 30% margin, so each price fell to its cap in seconds, whatever the buy box was paying.

Found a few minutes later. Fixed by typing a max at the old price.

**Rule:** read the strategy's min and max before any write that turns repricing on. Type a max in the same write only when the cap would cut the price. Read the price back 10 seconds later.

We over-corrected first and typed a max at today's price on every switch-on. That blocked prices from rising, so it's now the exception (see [05-switch-on-and-shipping.md](05-switch-on-and-shipping.md)).

### 2. A breakeven floor chased a lone lowball

The listing had sold at about $50 for a $9 profit. Then one seller listed at $41, right at our breakeven floor.

The repricer followed, and the next unit sold for under 50 cents of profit. The next 2 sellers were still at $49 and $50.

**Rule:** runner rule 1, the gap. Price against seller 2 when seller 1 is alone and far below.

The first proposed fix was wrong too: raise every breakeven floor to a 10% margin. The owner: "It's fine to breakeven if needed. But when a listing has a big gap like this between seller 1 and 2 it should play differently." A breakeven floor is right when the whole market is down there.

### 3. No shipping cost in the repricer

The margin floor leaves the label out on any FBM listing without one.

**Rule:** every active FBM listing gets a shipping cost, estimated from real labels.

### 4. Repricing on, no buy cost

With no cost the repricer has no margin floor, and the price parks at the strategy's automatic max. A listing like that can sit far over the market for a long time and still look "active".

**Rule:** no buy cost, no proposal. Enter the cost first.

## Proposal mistakes

These were caught on the card, before any write. That's the approval loop doing its job.

### 5. Cut to a dip that had only just appeared

A card proposed a deep cut to reach today's lowest price. That price was brand new. The usual low was a few cents under our floor.

**Rule:** read 90 days. Propose the smallest floor change that reaches a price the market comes back to.

### 6. Read idle days as "priced wrong"

A listing with 0 sales in 90 days had been competitive on 0 of those days. Idle days with no competitive days say nothing about whether the item sells.

**Rule:** every card shows the days the listing could have won.

### 7. Treated Amazon like any other seller

The first cards treated a match with Amazon the same as a match with a third-party seller. In our history, a price level with Amazon showed up in the buy box less often than one a few percent under.

**Rule:** read whether the low seller is Amazon, and use a separate setting for it (ours starts at 8% under). You can still win against Amazon, the regional buy box most of all; see [03-floor-finder.md](03-floor-finder.md).

### 8. A "move back up" card with a floor over Amazon

**Rule:** no card proposes a floor over the lowest other seller. We removed the move-back-up card.

### 9. Proposed strategy changes for listings that were switched off

**Rule:** before judging any setting, check it was in effect over the period you're judging. Switch on first, keep the strategy, look again in 14 days.

### 10. Called a deliberate high price a mispricing

**Rule:** count the sellers. With 1 or 2 others in a market with demand, say so and expect a skip.

### 11. Flagged the scheduled raise as a setup problem

Our repricer raises listings to max for a short window every few hours. We asked to turn it off on slow listings. The owner runs it on purpose: other sellers' repricers may follow the raise, and the buy box price goes up with it.

**Rule:** ask what's deliberate before calling it broken. And remember that a max you set is also the price the listing jumps to in every raise, so pick one you'd be glad to sell at.

### 12. "Hold for January" from past Januaries alone

A past seasonal rise means nothing if the product was replaced, recalled, or is on sale at retail today. And "discontinued" usually pushes the price **up** as stock runs out; we'd read it the other way.

**Rule:** a hold needs a current-events check per item and the seller-count trend. Sellers going from 6 to 2 supports a hold. 10 or more, or a rising count, doesn't. In our backtest the trend predicted price and the raw count didn't. When the check wasn't done, the card says "not checked".

## Code mistakes

### 13. A trial pass changed the memory

The rule function ran once as a trial and flipped its flags. The real pass then saw "already released" and never wrote the release.

**Rule:** rules run on a copy. The copy is kept only when the write went through. Test whole cycles.

### 14. The withdraw step voided another script's cards

**Rule:** a proposer withdraws only cards it posted.

### 15. A dry run inside a raise window

Every price read at its max, and the cards that came out were wrong.

**Rule:** read prices away from the raise schedule, and note the time on anything you report.

### 16. Our own offer in the ladder, and one seller counted twice

**Rule:** drop your own offer; one offer per seller.

### 17. Old gaps

Rule 1 held floors over "lowballs" that had been there for 3 months.

**Rule:** the gap-release card and the 30-day pause.

## Added 2026-12-17

### 18. Left listings parked at the strategy cap

A batch of switch-on cards was approved. A few of those listings had no buy box and no typed max, so the repricer sent each price to the strategy's cap, far over the market.

We saw it and left them there on purpose, as the test set for rule 4. Amazon deactivated them for a high price error that same evening, a little over an hour after the switch-on. The one listing where a max had been typed by hand stayed active.

**Rule:** never leave a listing at the strategy cap, even as a test. A switch-on for a listing with no buy box types a max in the same write. A listing with repricing on and no buy cost sits at the cap the same way (mistake 4).

### 19. A stale cost cache, caught in log mode

Rule 4 first read each listing's cost and floor from a snapshot file that was a day old. Most of the no-buy-box listings weren't in it. The rule would have skipped them without a word and looked like it was working.

Log mode showed it before anything was written.

**Rule:** a new rule runs in log mode first, and you count its log lines against the listings it should cover. Cost and floor come from the live listing, cached for a few hours at most.

### 20. Matched a dip that was under an hour old

A switch-on card was approved, and the repricer matched the buy box. The unit sold within the hour.

The buy box had sat at one level for over a month, held by FBA sellers. They sold out that evening, and it fell to the next seller's much lower price. The card was applied under an hour after the fall, and the sale went through well under the price the listing had held for a month.

FBA sellers leaving is a sellout. That's the time to hold or raise. We cut.

**Rule (proposed, not built):** a dip guard. Before any card or rule lowers a price, read 30 days of buy box history. When today's buy box is 8% or more under its usual level and under 3 days old, hold at the usual level with a typed min just under it, and say so on the card. The 8% and the 3 days are guesses.
