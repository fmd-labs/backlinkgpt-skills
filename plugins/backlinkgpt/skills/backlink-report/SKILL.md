---
name: backlink-report
description: Summarize new, lost or unreachable backlinks and domain rating changes over a requested period.
---

Use list_backlinks with view won and sinceDays for recent wins. For losses use view lost. An unreachable page means the last check could not read it. Keep those separate from losses. For a full count use totalCount, and follow nextCursor when the user needs more records.

Group wins by target page and show source URL, anchor, follow status and date. Count unique referring domains separately from links. For authority trends compare dated measurements from get_authority_growth. Mention gaps and avoid attributing a rating change to one link. Omit deal contacts and costs unless specifically requested.
