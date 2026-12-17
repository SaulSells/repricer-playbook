# Repricer playbook

A set of rules that sit on top of an Amazon repricer you already pay for. They do 2 jobs:

1. **Set a listing's min and max by themselves** when the offer ladder says the repricer is about to do something dumb (chase a lone lowball, stay capped after the cheap sellers sold out, sit at the max when the buy box is gone).
2. **Send you a card on Discord** for every bigger change (lower a floor, switch repricing on, add a shipping cost). Nothing happens until you tap the check. One tap, one write.

We run this on our FBM listings with the Aura repricer. The rules work with any repricer that has a typed min, a typed max and strategies. One file holds what is specific to Aura.

## These are our rules. Build yours.

The rules in here fit how we sell. They aren't the only way to sell, and they shouldn't box in what you build.

Plenty of sellers price well over the buy box and still get sales, because of the regional buy box, shipping speed and other things a repricer's settings can't see. A rule set for that seller looks very different from ours.

What carries over is the layer. You pull your own listing and offer data, you write rules on whatever factors matter to you, and those rules adjust the repricer you already use. Read our rules as worked examples of that.

## Who this is for

An Amazon seller who works with an AI coding agent (we use Claude Code). You read the rules and decide which ones you want. Your agent reads the same files and builds them against your accounts.

There's no code in this repo. Every account is wired differently, and an agent writes this code in a day or 2 once the rules are clear. The rules are the hard part: each one cost us money or a rejected proposal before it looked the way it does here.

## What you need

- A repricer with min, max and strategies, and some way for a script to read and write a listing. Ask your repricer for API access first (see [07-aura-notes.md](07-aura-notes.md)).
- Amazon SP-API access, to read the offers on your listings.
- A Keepa API key, for 90 days of per-seller price history.
- A Discord server that only you own, and a bot in it.
- A small server that's always on. The cheapest cloud VM is enough.
- Your buy cost for each listing. Without it nothing below can work out a floor.

## Reading order

| File | What it holds |
|---|---|
| [01-how-it-fits.md](01-how-it-fits.md) | The parts and who is allowed to change what |
| [02-runner-rules.md](02-runner-rules.md) | The 4 rules that run by themselves (rule 4 is in log mode), and how they remember what they wrote |
| [03-floor-finder.md](03-floor-finder.md) | How to find the right floor for a listing that isn't selling, with the measured buy box table |
| [04-approval-loop.md](04-approval-loop.md) | The Discord card: tap, apply once, read back, never resend |
| [05-switch-on-and-shipping.md](05-switch-on-and-shipping.md) | Turning repricing on safely; giving every listing a shipping cost |
| [06-mistakes.md](06-mistakes.md) | What went wrong and the rule each mistake produced |
| [07-aura-notes.md](07-aura-notes.md) | Aura only: sign-in, fields, quirks |
| [08-not-built-yet.md](08-not-built-yet.md) | The gaps we know about |
| [09-findings.md](09-findings.md) | What the data showed: no buy box, coverage, inactive listings, an early backtest |
| [BUILD.md](BUILD.md) | Hand this one to your agent: build order, tests, safety limits |

## How to start with your agent

Clone the repo into the project where your agent works, then say something like:

```
Read every file in repricer-playbook/, whole. Start with BUILD.md.
Then ask me the questions in its first section before you write any code.
```

## The numbers in here

Every price, cost and listing in the examples is made up. We left out our own results and counts on purpose. The thresholds (10% gap, 30% of 90 days, 8% under Amazon) are the settings our rules use.

Your category will differ. Treat each threshold as a starting value and measure on your own listings.
