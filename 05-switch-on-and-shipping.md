# Switching repricing on, and shipping costs

## Listings with repricing off

Listings end up with repricing off for all kinds of reasons. Some are off on purpose, and some were never set up.

A listing with the repricer off that hasn't sold tells you nothing about its strategy. The strategy was never running. So the first proposal for such a listing is always "switch it on", never "change the strategy". (Our early proposals got this wrong: they suggested an aggressive strategy change for listings that weren't being repriced at all.)

## Which ones get a card

A listing gets a "Switch repricing on" card when:

- Repricing is off.
- It could match the lowest other seller and still make a **20% margin or more** after the Amazon fee and shipping.
- The market sells.

These cards aren't on a timer. We run the finder on demand and send a batch.

## What the tap writes

1. Repricing on.
2. The strategy stays, with one exception below.
3. A typed max, only when it's needed.
4. The buy cost, from your own records, where the repricer has none.

All in one write. Then read the listing back about 10 seconds later and compare the price with the price before.

## The typed max rule

**Before turning repricing on, read the strategy's own min and max rules and work out both prices for this listing.**

A strategy's max rule is a ceiling. A listing that was priced by hand while repricing was off can sit far above that ceiling. Turn repricing on and the repricer drops the price to the cap within seconds, whatever the market is paying.

That happened to us. A made-up example of how it goes: priced at $80, buy box at $84, strategy cap at 30% margin, which comes to $45. The repricer moves it to $45 at once.

Our first fix was "always type a max at today's price when switching on". That was too strict.

A max at today's price blocks every rise. On a listing whose market had recently been higher, the price couldn't follow it back up. And a typed max only repeats the job of the strategy's cap, while being worse at it: the cap moves when a cost changes, and a typed number stays where you left it.

So the rule now is:

- Strategy cap is **under** today's price (it would cut): type a max at today's price.
- Strategy has **no cap rule**: type a max at today's price.
- The listing has **no buy box**: type a max at today's price. A buy-box-only strategy would otherwise send it to the cap (mistake 18 in [06-mistakes.md](06-mistakes.md)).
- Otherwise: leave the max empty and let the strategy's cap be the ceiling. The cap still guards against a runaway high price.
- A max the owner already typed is kept as it is.

## The starter strategy

Our account's default strategy has a tight band: floor at 20% margin, cap at 30%. Almost any hand-priced listing sits over that cap.

So listings on that default move to a starter strategy with a wide band (floor 20% margin, cap 60%) as part of the switch-on card. Listings on any other strategy keep it.

Give yourself one of these before you send your first switch-on card.

## Two more traps

**No competitor.** Some strategies don't reprice at all when no other seller is on the listing. A listing like that needs a typed min just under the typed max to hold its price.

**No buy cost.** Repricing on with no buy cost means the repricer can't work out a margin floor. Those listings sit at the strategy's automatic max, which can be far over the market. Enter the cost first.

## High price, few sellers

A listing priced far over the only other seller isn't always a mistake. It can be a deliberate wait.

With 1 or 2 other sellers and real demand, the cheap seller sells out and the high price becomes the only offer. Matching the low seller gives that away.

So the card counts the other sellers and says so. With 1 or 2, it expects a skip. Our guess is that matching makes sense from 3 sellers up with steady supply; that number is untested.

## Shipping costs

FBM only. If the repricer has no shipping cost for a listing, its floor and its margin leave the label out. A "20% margin" floor is then really 20% minus the label, and on a heavy item that's a loss.

**Every active FBM listing gets a shipping cost.** The estimate, in order:

1. Your own label prices for that exact item, if you ever shipped it.
2. Else the median of your labels in the same billed-weight band. Billed weight is the larger of package weight and dimensional weight.
3. Else the median of all your labels.

The fill runs daily, before the floor finder, so every floor and every profit number on a card includes shipping.

Two rules keep it safe:

- **Never change a value a person typed.** The fill only corrects values that its own log shows it wrote (say, when real labels for the item arrive and disagree with the estimate).
- A higher cost means a higher floor. When the fill would **raise a price at once**, it doesn't write. It sends an "Add shipping cost" card.
