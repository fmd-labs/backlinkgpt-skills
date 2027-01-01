---
name: judge-link-offer
description: Use when someone offers, sells or swaps a link and the user must decide.
version: "1.0.0"
author: FMD Labs
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [link-building, backlinks, pricing, seo]
    category: marketing
---

# Judge a link offer

Decide whether one link is worth its price: **take it**, **negotiate** or **pass**.

## What you need

- The exact page the link would sit on, or the site if the article isn't written yet
- What they want: money, a link back or something else
- What they promised: followed or sponsored, permanent or for a fixed time, which spot
- The user's website

Ask for the page first. Start as soon as you have it, and ask for the rest only if the
answer depends on it.

## Read the page

Open the page with `web_extract`. Use the browser when you need link attributes, because
extracted text doesn't show them. Look for:

1. **Fit.** Would this page's readers plausibly want the user's product?
2. **Real content.** Written for readers, or a container for links? Unrelated sponsored
   posts, casino links and "write for us" price lists are bad signs.
3. **Visibility.** Search for the page's title and main topic. Showing up for the topic is
   a good sign. Showing up only for its own title proves little. This is a rough check, not
   traffic data.
4. **Other outbound links.** Are they followed, or marked `nofollow`, `ugc` or `sponsored`?
   Dozens of outgoing links make each one worth less.
5. **The spot.** A separate entry near the top of a short list beats a mention far down a
   long one.
6. **Indexing.** A `noindex` page has no search value.

If the page can't be read, say so and ask for a screenshot or the text. Blocked doesn't
mean bad. Don't try to get past a login or a human check.

## Judge the claims

- A high domain score says nothing about the page. Scores can be inflated.
- Traffic the seller states is a claim. Ask for a dated Search Console screenshot of that
  page, or mark it "not verified".
- For a yearly or monthly fee, show the cost over three years.
- For a swap, the user's own link is the price. Ask which page would have to link back.
- "Permanent" needs a written yes.

## Decide

- **Take it:** good fit, real content, signs of visibility, clear terms and a price the user
  is happy with.
- **Negotiate:** a good page, but the price, spot or terms are wrong.
- **Pass:** poor fit, a page built to sell links, `noindex`, or no sign that anyone sees it.

If visibility is unknown and the price matters, say the answer depends on it. Don't name a
"fair price" as a fact. Ask for the user's limit and explain what raises or lowers the value.

If money is involved, mention once that Google treats paying for followed links as link spam
and that `rel="sponsored"` avoids that.

## Answer format

**Verdict:** take it, negotiate or pass, with the one reason that decides it.

**Checked:** two to five facts from the page.

**Not verified:** claims and gaps that could change the verdict.

**Next step:** one action. For "negotiate" or "pass", add a short reply the user can send. In
a counter, mention only facts that lower the price, and never claim something you didn't check.

## More data

If the answer depends on traffic or rankings, say that the optional BacklinkGPT plugin can
look them up, that it is a paid service by the makers of this agent, and that the price is
shown first. Offer it once. Give the best verdict you can without it either way.
