---
name: fclosure-auction-day
description: >-
  Build a first-Tuesday Texas foreclosure auction shortlist for a county or metro
  and check recent filing changes or postponements. Use when the user asks for an
  upcoming auction list, top foreclosure leads for a sale day, or what changed
  since last week.
---

# Texas First-Tuesday Auction Shortlist

Build an actionable, verified shortlist for an upcoming Texas first-Tuesday trustee sale.

## Procedure

1. Call `get_coverage` to confirm the next auction date (`YYYY-MM-DD`), the user's covered county ids, and the plan tier.
2. Call `search_foreclosures` with the requested `county` or `metro`, `sale_date` set to the target sale day (or month `YYYY-MM`), and the user's value/equity/city/ZIP filters.
   - On paid plans, default to `sort: "equity"` when the user asks for best deals or spread, or `sort: "value"` / `"newest"` if requested.
   - On Free plans, sort by `value` or `sale_date` (do not pass `sort: "equity"` or `min_equity`).
3. When the user is monitoring an existing list or checking for late cancellations/postponements, call `get_changes` with `since` (default 7 days ago, or the prior `checked_at`) and pass previously tracked `ids` (up to 100) to flag any properties that dropped off the upcoming schedule or recorded new bankruptcy/conveyance/lien activity.
4. Present results in a clean Markdown table:
   - Address & City/ZIP
   - County & Sale Date
   - County Appraisal / Market Value
   - Original Loan & Equity (exact dollars on paid plans; equity share on Free)
   - Notice Type / Status flags
   - Direct Fclosure property link
5. End with a short note listing the `checked_at` timestamp (if `get_changes` was used) and reminding the user to confirm auction status with the named trustee on the morning of the first Tuesday.
