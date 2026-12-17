# Build brief for the agent

You're an AI coding agent, and a seller has asked you to build this playbook on their accounts. Read all 10 other files first, whole. This file is the order to build in and the limits to hold.

## Ask the seller first

The rules in this playbook are one seller's. Don't copy them in by default. Ask the seller how they price (match the buy box, hold over it, something else) and which rules they want, then build those.

Before any code:

1. Which repricer, and has the seller asked it for public API access? Ask before you try anything else.
2. Where do buy costs live? Are they already in the repricer?
3. FBM, FBA or both? (Everything here was built for FBM. The shipping file doesn't apply to FBA.)
4. Does the repricer raise prices to max on a schedule? At what times?
5. Which strategies exist, and what are each one's min and max rules?
6. Which listings are priced high on purpose?
7. What may the code change with no approval? Our answer was: typed min and max, upward only, and shipping costs that don't raise a price. Later the owner added one case that can lower a price: rule 4, on listings with no buy box.
8. Where will it run, and where do secrets live?

## Limits that hold from the first minute

- **No secret passes through you.** No token, cookie or key in chat, in a command line, in a log or in a commit. The seller seeds secrets into mode-600 files; your code reads the files.
- **Dry run is the default.** Every script prints what it would do. Writing takes an explicit flag.
- **Every write logs the value it replaced.**
- **No strategy change without a tap.**
- **Never resend a write after a timeout.** Read back instead.
- When a rule and the seller disagree, the seller is right. Write down what they said, word for word, next to the rule.

## Build order

Each step ends with something the seller can check.

### 1. Read-only client for the repricer

Read one listing. Read all listings. Read the strategies with their min and max rules. Print a count of listings by: repricing on or off, has buy cost, has shipping cost, has typed min, has typed max.

That table alone usually finds money. Show it to the seller.

### 2. The ladder

SP-API offers for every managed listing, batched. Drop the seller's own offer. One offer per seller. Landed prices.

Check: pick 3 listings and compare your ladder with the Amazon offers page by eye.

### 3. The rules, pure

Write `decide(listing, ladder, record)` with no I/O. Write the rule tests from [02-runner-rules.md](02-runner-rules.md): each rule firing, each skip condition, each release, both rules holding the max at once.

### 4. The cycle, against a fake

Write the cycle and a fake repricer. Write the cycle tests: raise, release, restore, failed write, repricing off, paused listing. Rules run on a copy of the record.

### 5. Offline dry run

Save one real set of ladders and listings to disk. Run the cycle on them and print every intended write with the profit per unit before and after. The seller reads the whole list.

Expect corrections here. Ours added skip conditions.

### 6. The write, on one listing

Add the write to the client. The seller picks one listing. Write, read back, undo from the log, read back again.

### 7. The runner, live

Put it on a 5-minute timer with `--live`. Watch the write log for a day. Then deploy changes this way every time: stop the timer, copy, run both test files on the server, do a dry run, start the timer.

### 8. The approval loop

Build [04-approval-loop.md](04-approval-loop.md) against a fake Discord and the fake repricer. All 8 tests. Then the seller creates the bot, seeds its token, and approves one real card on a listing they choose.

### 9. Shipping fill

Dry run first, and show the seller the listings whose price would rise.

### 10. The floor finder

Start with the history reader and print, per idle listing: days listed, days competitive, days in the buy box, days Amazon was lowest, the usual low. Show that table before you propose a single floor. Then fill in the buy box table from [03-floor-finder.md](03-floor-finder.md) with the seller's own data, and use their numbers.

Send the first cards capped at 5.

### 11. Gap release, then switch-on

Both reuse the approval loop. The switch-on finder goes last because it has the most ways to cut a price by accident.

### 12. Rule 4, in log mode

Build it last, after rules 1 to 3 have run live for a while. Give it a switch with off, log and live. Run it in log mode for a day and count its log lines against the listings with no buy box: every one should have a line or a stated reason for a skip.

Go live on a handful of listings the seller picks, and read each price back after one cycle. We haven't got past log mode ourselves, so you're on unproven ground here.

## How to report

Answer in numbers: listings read, writes made, cards sent, cards skipped and why. Say "not tested" for anything that hasn't run on the live system. When a card or a write turns out wrong, find out why from the data before you change a rule.
