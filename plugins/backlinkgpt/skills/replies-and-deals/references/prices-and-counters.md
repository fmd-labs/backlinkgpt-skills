# Prices and counters

Most publishers who answer a link pitch with a price are selling, and most of what they sell is not worth the price. The job is to pay a fair one-time amount for a permanent followed link on a page people (or AI answers) actually read, or to get it free, and to pay only for what is live.

Our own numbers, as rates: the median price asked was about $150, counters cut asks by about 39%, and about 15% of paid placements had a problem later, mostly links paid upfront that lost their followed status. Before a price table existed, a model called €800 for a guest post on a 4,600-visit site "fair". The rules below exist because of mistakes like that.

## 1. The walk-away

In this order:

1. **The workspace's price policy** (`get_workspace_profile` → `pricePolicy`). `walkAwayTiers` by the organic visits a month of the exact page the link would sit on; the highest tier the page reaches applies; `maxPerLink` caps it. 0 means never pay.
2. **Without tiers**, BacklinkGPT's fair price table (`fairPriceTiers` in the same read), by the site's organic visits, with these page rules on top:
   - $0 for nofollow, sponsored or ugc links, labeled sponsored slots, banners and ads (unless the policy's `neverPayFor` leaves `sponsored` out, see section 4).
   - $0 for an inflated site (DR 25+, under 2,000 visits, under 0.3 visits per referring domain) or a no-audience site (under 50 visits and 25 keywords).
   - $0 for an insertion or listing on a page the SEO index doesn't see at all (no ranking keyword, no visit) and AI answers don't cite.
   - A page with 1,000+ visits of its own: one tier up. 100+ followed outbound links on the page: x 0.6.
   - Guest post (a new article): x 1.5, judged on the domain. Expiring (12 or 36 months): x 0.4. "At least 24 months" counts as permanent.
3. **Round**: to $5 under $100, to $10 above. In their currency.

The walk-away is private. It is the most you accept, never your opening number.

## 2. Who names the first number

- First touch and last touch: ask theirs ("what would you charge for a spot in "<title>"?").
- Open to paid, no price yet: ask theirs.
- They ask for your budget outright: answer with a number, low, with one factual reason (a permanent normal link, what comparable links cost). Bouncing the question back stalls the deal; the first number frames it.
- Never put a fallback in writing ("if not, #5 also works"). Fallbacks stay internal and come out only after a refusal.

## 3. Judge the quote

Convert to USD roughly. A recurring fee counts as one year of it.

| Their quote vs walk-away | Your move |
| --- | --- |
| More than 10% above | Counter at 40 to 50% of their ask, never above the walk-away |
| Within 10%, ask about $100 or less | Take it as quoted |
| Within 10%, ask above $100 | One light counter about 15% below, "at that number we have a deal" |
| Half the walk-away or less | Take it quickly |
| Page worth $0 | No counter. If our earlier messages already offered to pay, one token offer of at most $50; otherwise ask whether a free mention works |
| Recurring fee | A one-time price for a permanent link, or pass |
| Far above (4x or more) | Recommend a pass, unless the AI-citation read (section 4) says the page is worth more |

Across rounds: never open below your own last number; concede in shrinking steps, never twice in a row without gaining something (permanent instead of 12 months, followed, a better position, a fast yes); a fair price they hold firm on, take; above the walk-away, state the number that works and leave the call to the user. Several options: the cheapest that still gets a followed link (free mention, then swap if allowed, then paid). A repeat seller gets a lower price, never a higher one.

## 4. Pages valued for AI citations

Needed before any price, counter or decline on a page whose value is mainly that AI answers cite it. A bare count is not enough.

1. Score the **exact URL** that would hold the entry, not the domain (`list_ai_visibility_citations`, `list_ai_visibility_answers` filtered to its prompts). A seller's other pages, or a sister site of the same network, often carry the citations: check them, and buy the one cited on the brand's gap prompts, not the one pitched first.
2. Per prompt that cites the page: citations, engines, first and last date, and the brand's named share on that prompt over 28 days per engine (engines that answer without web search excluded).
3. Verdict: cited on prompts where the brand is weak (named in 20% of answers or fewer) and cited in the last 7 days: worth up to about 3 times its tier. Cited only on prompts the brand already wins (named 40%+): its tier, no more. Cited by one engine only, last cited over a week ago, or first cited days ago: say it plainly; a "lifetime" offer on a page cited for days is a bet.
4. Position is part of the price: AI answers quote the first entries and the opening line of each entry. Ask for a top-5 spot, or a numbered entry rather than an intro sentence; pay a little more for it when the price difference is small. A bottom slot on a list of 30+ is worth little.
5. Link type: AI reads the entry's text, not its rel. For a page bought for search value, ask for a "permanent followed link". For a page bought only for AI citations, don't name a rel: ask for "a normal entry with a link, like the other entries", and a guaranteed term. Accept a sponsored label only if the policy's `neverPayFor` doesn't list `sponsored`.

The read sets your private ceiling and never goes into the email. Show the user a table (prompt, citations, engines, last cited, named share), a verdict and the most it justifies.

## 5. The counter that works

For a counter below their number:

1. A thanks line.
2. One or two facts that push the price down, checked today and verifiable by them: the page's weak search numbers, citations that faded ("cited often in October, about once in the last two weeks"), a nofollow or sponsored label. Only facts that lower the price; strong numbers stay out.
3. "So $X is more than it's worth to us right now. We can do $Y one-time for <exact scope>, linking to <target>."
4. The invoice details and "once it's live, please send the invoice and we're happy to pay".
5. A plain walk-away line: "If not, no problem, and thanks anyway."

Other shapes: a cheap short term now with a top-up in writing ("$X for 6 months; if it works, $Y more and it stays permanently"); a numbered list position with "could you confirm the position and the term before we go ahead?" (count the list's entries first).

A seller who changes agreed terms (the invoice says 12 months where permanent was agreed): repricing is fair. Counter, or offer removal as the clean alternative; don't pay the original invoice.

## 6. Money guard: every draft that touches money

Check line by line; any hit, rewrite and check again.

1. Every amount is their quote, our counter, or a number both sides named.
2. No amount per period ("$120/month", "per year", "monatlich") as our offer.
3. No money for what `neverPayFor` lists.
4. No "as agreed" about a price they didn't accept.
5. No date for a payment (today, this week, sofort).
6. No DR, traffic or citation numbers except facts that lower the price in an approved counter.
7. No yes before terms are complete.
8. No claim a payment was made, started or scheduled unless the thread shows it.
9. Billing details only from `get_workspace_profile`; a missing one "follows separately", and the user is asked.
10. For institutions and ask-first competitors: no amount, no "we'd pay", no request for their invoice.
11. "We're open to paid placements" at most once per thread.

## 7. Declines

- Our pitch offered paid inclusion and they come back with a price we won't pay: "the paid spots we had budget for this quarter are taken", never "doesn't make sense".
- Standard: "Thanks for the rates and the details. It doesn't match for us right now, so we'll pass for now. If that changes, I'll get back to you."
- On an invisible page, don't re-offer a swap.
- Whether a decline goes out or stays silent is the user's call.

## 8. Risk

Paying for followed links is against Google's spam policies, which ask that paid links carry `rel="sponsored"`. The user carries that risk, and a price policy with `maxPerLink` 0 exists for users who don't want it. Keep it low: real editorial pages with a real audience, brand anchors, no link farms, networks or sitewide links, paid links a small share of all links won. Don't lecture a user who has decided; state the risk once at setup.

## Scripts

These show the moves, not the words: write in the sender's voice.

Their quote is high:

```text
Hi Maya,

Thanks, a permanent followed link works for us. For an insertion like this we usually pay around $130 one-time, which is what comparable links cost. If that works, I'll send the snippet for the "Billing" section.

Jane
```

Monthly fee:

```text
Hi Maya,

Thanks for the details. A monthly listing isn't something we'd pay for, but a permanent entry for $120 one-time would work. Is that possible?

Jane
```

Terms incomplete:

```text
Hi Maya,

$100 sounds fair. Two checks before we go ahead: will the link be a normal followed link, and will it stay up permanently?

Jane
```

German, Sie register:

```text
Hallo Frau Weber,

danke für die Rückmeldung. Für eine dauerhafte, normale Verlinkung in einem bestehenden Artikel zahlen wir üblicherweise rund 110 € einmalig. Passt das für Sie?

Viele Grüße
Jane Doe
```
