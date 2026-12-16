# The approval loop

A proposal is **one change to one listing**. It shows up as a card in a private Discord channel with a check and a cross already on it. Tap the check and it's applied, once. Tap the cross and it's skipped. Ignore it and nothing changes.

The whole design in 4 steps: card, tap, apply once, read back.

## Why Discord, and how little of it

You already have it on your phone, and a reaction is a 1-tap answer.

- A **webhook can't do this.** A webhook posts and can't read a tap. You need a bot with a token.
- The bot uses plain REST polling. No socket, no inbound port, nothing listening on your server.
- One call, `GET /channels/<channel>/messages?limit=100`, returns the reaction counts of every recent card. A count of 1 is the bot's own reaction, so that card has no tap yet. A quiet poll costs that one call.
- We poll every 15 seconds.
- Only one user id counts: the server owner's. Anyone else's tap is ignored.
- When a card has both, the cross wins.

Ours is one small Python file with no dependencies.

## Proposing

```
propose(key, listing, patch, expect, card)
```

- `key` makes the ask once-only, for example `<listing id>:floor:2027-01`. A key that was already proposed returns False and posts nothing.
- `patch` holds the fields to write on approval.
- `expect` holds the fields that must still have these values at approval time. It's the listing as the card showed it.

A card that closed with no decision (void, expired, failed, unknown) may be sent again under the same key. A card you answered, either way, never comes back that month.

## The status machine

```
pending  -> applying -> applied
                     -> failed
                     -> unknown
pending  -> skipped        (you tapped the cross)
pending  -> void           (the proposer withdrew it: the facts changed)
pending  -> expired
```

## Applying, step by step

On a check from the owner:

1. Read the live listing. Compare it with `expect`. If the listing moved since the card was posted, don't apply; mark the card and say why.
2. **Save the status `applying` to disk.**
3. Send the write.
4. Read the listing back from the repricer.
5. Set the status from what the read-back shows, and edit the card with the real outcome.

Step 2 comes before step 3, and that order is the safety of the whole thing.

Say the write times out. Did it land? You don't know. On the next poll the card is already `applying`, so the poller **only reads the listing back** and reports what it finds: applied, failed, or unknown. It never sends the write a second time.

The same holds for a crash between steps 2 and 3. The worst case is a card that says "unknown, check this listing". A double write can't happen.

Three more rules:

- If the record file can't be read or written, do nothing. The once-only record fails closed.
- One bad card never stops the poll. Catch it, mark it, go on to the next.
- One poller at a time. Use a lock.

## Withdrawing

Each proposer withdraws its own stale cards on its next run (the market moved, the listing sold). It voids them and edits the card.

It must touch **only its own cards**. Ours once voided waiting cards that a different script had posted, because it treated every pending card it didn't recognise as stale. Tag each record with the proposer that made it.

## The card

The owner picked this layout after rejecting these: a wall of plain text, a long "if you tap this, then" paragraph, and a stripped-down card with too little on it.

```
[author line]   Floor finder · idle 74 days
[title, linked] Trim the floor: Blue Widget 2-Pack

  Price now      Lowest seller    Buy box
  $52.00         $47.98           $47.98

  Floor now      Breakeven        Days competitive (90)
  $52.00         $41.00           4

Proposed
  $52.00 -> about $47.98 · strategy unchanged · new floor $47.50
  Profit $6.98 after fee and shipping

Hold check
  Sellers 6 (steady) · same months last year: flat · current events: not checked

[Amazon] [Keepa] [Repricer]
```

What the owner asked for by name: the new price, and the profit after fee and shipping.

Each card type has its own colour, so the channel reads at a glance: floor changes, gap release (blue), switch on (teal), shipping cost (purple).

Be honest on the card. Ours says "current events: not checked" because no checker exists yet. And the expected price is an estimate, a match with the lowest seller; the repricer decides the real one.

## Tests worth writing

- Approve: one write, read-back matches, card says Applied.
- Skip: no write.
- The listing changed after the card was posted: no write.
- **Timeout on the write: the next poll reads back and never resends.**
- Crash after `applying` was saved: same.
- **Record file unreadable: no write.**
- A tap from a user who isn't the owner: ignored.
- Same key proposed twice: one card.

Our tests run against a fake Discord and a fake repricer. Do the first real approval by hand on a listing you can afford to get wrong, and watch the read-back.
