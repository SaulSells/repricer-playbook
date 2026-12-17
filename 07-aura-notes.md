# Aura notes

Everything in the other files works with any repricer. This file is what we learned about Aura (goaura.com) in December 2026. It will go stale; check each point before you build on it.

## Getting access

**Ask your repricer for a public API first.** Email support, say what you want to automate, and ask for a key and the docs. Do this with every repricer, every time. An official key is the stable route and the one they'll support.

Our account had no API key. It can still be possible to drive a repricer from a script without one, and we got that working with Aura. We aren't publishing how.

If you go that way, know what you're taking on: it's unofficial, it can break without notice, and you should read your repricer's terms before you start.

Whichever route you use, keep the credential away from your agent. It lives in one file, mode 600, outside any repo, and your code reads the file. It never appears in a chat, a log or a command line.

## How the engine prices

On our strategies Aura matches the lowest competitor or the buy box, floored at the min and capped at the max. A typed `min_price` or `max_price` on the listing overrides the strategy's own rule.

A strategy carries its own min and max rules (for example "min: 20% margin, max: 30% margin"). The listing shows the floor the strategy worked out as `auto_min_price`. Runner rule 1 skips a listing when its new floor would be under that.

## What a strategy can compete against

These are the settings Aura showed us in December 2026.

**Competition types:** buy box only, lowest overall, lowest FBA, lowest merchant-fulfilled, lowest FBA then merchant-fulfilled, lowest FBA then buy box. There's no "buy box, then lowest offer" type. That missing type is why runner rule 4 exists.

**Filters on who counts as a competitor:** featured offers only, exclude Amazon, exclude back-ordered offers, exclude by feedback rating, exclude by handling time in days. The feedback filter takes a rating percentage and has no minimum number of ratings, so a seller with 2 perfect ratings passes it.

**No competition.** On a buy-box-only strategy this setting is labelled "When the Buy Box is suppressed". The choices: use the max price, use the min price, don't reprice, or a custom price (a fixed amount or a percent off the current, min or max price). The custom choice is a blind step down toward the floor.

Ours were set to "use the max price". With no buy box, each of those listings sat at its typed max or, with none typed, at the strategy cap.

What we saw on other strategy types with no buy box:

- A lowest-overall strategy priced at the lowest offer.
- Aura's AI strategy has an option to lower the price step by step until the buy box comes back. With a buy cost, those listings sat at the floor or just under Amazon's threshold. With no buy cost, they sat at the cap.

Aura's listing record copies Amazon's buy box state. It was stale on one of our listings, so read that state from SP-API.

## Field quirks

- A single listing read returns `strategy` as an object. The list view returns `strategy_id`. Normalise it in your client.
- Setting `min_price` or `max_price` to null clears the typed value. Good: that's how a release hands control back to the strategy.
- Setting `note` to null does nothing. Send an empty string to clear a note.
- A write with min equal to max is refused (HTTP 400). Leave a gap, even 50 cents.
- Shipping cost for FBM lives in `additional_costs`.
- Some strategies don't reprice when no other seller is on the listing. Those need a typed min just under the max.

## The scheduled raise

Aura can raise every listing to its max price on a schedule. On our account that's a short window every few hours, through a setting on the strategy plus a workflow that pushes listings to max.

It's deliberate (see mistake 11 in [06-mistakes.md](06-mistakes.md)). What it means for your code:

- A max you write is the price the listing jumps to in each window.
- A new strategy gets no raise until you add it to the workflow's filter. Say so on any card that moves a listing to a new strategy.
- Don't read prices or the buy box inside a window and call it the normal price. Schedule the daily jobs between windows.

## Load

One cycle makes a handful of Aura calls: only listings with a pending change are read, then written. We've seen no rate limiting at that level. We haven't tested where the limit is and don't plan to find out.
