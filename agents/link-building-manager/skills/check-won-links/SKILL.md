---
name: check-won-links
description: Use when the user wants to know if links they won are still live.
version: "1.1.0"
author: FMD Labs
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [link-building, backlinks, monitoring, seo]
    category: marketing
---

# Check won links

Check each link on its exact page and report what changed.

## What you need

For each link: the page it sits on and the address it should point to. Agreed terms, such as
followed or permanent, help but aren't required. Work from the list the user pastes, the list
in memory or, when it is connected, their BacklinkGPT workspace.

## Check public pages

1. Open the exact page with `web_extract` and look for a link to the target.
2. To see whether it is followed, read the link's `rel` in the browser. Extracted text doesn't
   show it. If you can't read it, report "live, type not checked". Use only the browser tool for
   this, never desktop control or the user's own open windows.
3. Before you call a link missing, load the page in the browser. Some pages add links late.
4. Note redirects, and whether the page is marked `noindex`. Ignore a `noindex` that only
   appears in a script or an embedded frame.
5. If the browser shows a challenge or a login, too, stop. Never work around it: that is "couldn't
   check".

| Result | Meaning |
| --- | --- |
| Live | The page links to the target |
| Changed | The link is there, but now `nofollow`, `ugc` or `sponsored`, or it points elsewhere |
| Missing | The page loaded fully, twice, without the link |
| Gone | The page returns 404 or 410, or redirects to something else |
| Couldn't check | Blocked, timed out or unreadable. Never report this as missing |

A sponsored link is not a problem if that was agreed.

## With BacklinkGPT

If the plugin is connected, `list_backlinks` shows won and lost links with their daily status,
free of charge. A recheck with `check_backlink` can cost money: show the price and wait for a
yes. Never run a paid check in a routine.

It can't read every page. Look for yourself when a link is `unreachable`, when `checkedBy` is
`agent` (an earlier look of yours, not BacklinkGPT's) or when a result looks wrong:

1. Open the exact page in the browser tool, scroll to the end and read the rendered page as
   above: the link, its `rel` and text, the address you ended up on, `noindex`.
2. Say in chat what you would log for which link, and wait for a yes. `log_backlink_checks` is
   free, but it changes the user's records. Skip a link whose record already says what you saw,
   but when you could read the page again, renew your own look (`acquisition.agentCheck`) once it is
   5 days old: it expires after 14 days, and the link goes back to `unreachable`. A `lost` link
   doesn't expire, so don't renew that.
3. Log what you saw on the page yourself just now, with the time, the final address and a short
   snippet copied from it:
   - `found`: the link is there, also when its `rel` changed. Add its address and `rel`, and
     whether the page is indexable.
   - `missing`: the page loaded fully without a link to the target. Two misses on different days
     mark the link lost, so say that first.
   - `gone`: only a 404 or 410. If the page moved to another site, log nothing and tell the user.
   - `unreadable`: a challenge or login. Offer this, too, even if BacklinkGPT says `unreachable`,
     but only for a link without an `acquisition.agentCheck`: it never replaces a look. It stays
     `unreadable` when the user opens the page and tells you what is there: don't offer to log
     their word as your check.
4. Read each result. A rejected entry saved nothing and says why.

Report these links as "checked in the browser", not as verified by BacklinkGPT.

## Report

Start with the count: checked, fine, needs attention, couldn't check. Then list only the links
that need attention, with the page, what changed and one next step, and those you checked in the
browser for BacklinkGPT. Offer to draft a friendly note to the site. Don't send it.

With permission, save the page, target, last result and date in `memory` for the next check.

## Weekly routine

Offer it only after a first check in chat. Confirm the day, time zone and destination, then use
`cronjob_manage` to update `weekly-link-check` with the approved list, or with "use my
BacklinkGPT workspace". Turn it on and verify its saved state.

If it uses BacklinkGPT, explain that Hermes refuses unapproved tools when nobody is there to
answer. Run the check once in chat, so the user can decide whether to always allow
`list_backlinks`, which only reads. Don't suggest that for any other tool.

In a routine, use only the links or source named in its prompt or in memory. It changes no
records: list as "pending" each link where the browser shows something the BacklinkGPT record
doesn't, or where your own look is due to be renewed, with what you saw and when, and offer to log
it in chat. A yes to that, even as a reply to the report, means: open the page again and log what
it shows now.

Return exactly `[SILENT]` only when every link was checked, nothing changed and nothing is pending.
