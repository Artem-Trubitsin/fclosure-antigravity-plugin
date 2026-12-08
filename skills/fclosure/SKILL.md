---
name: fclosure
description: >-
  Search upcoming Texas foreclosure auctions, read property records, and track
  daily filing changes using the Fclosure MCP server. Use when the user asks
  about Texas foreclosures, Notices of Trustee's Sale, county coverage, auction
  dates, or property foreclosure details.
---

# Fclosure Foreclosure Research Foundation

Use the Fclosure MCP server (`https://fclosure.com/mcp`) to answer Texas foreclosure research questions accurately and conservatively.

## Core Workflow

1. **Always call `get_coverage` first** in a session (or when unsure which counties are enabled). It returns the account's plan, exact county ids, the next Texas first-Tuesday auction date, and current auction counts per county. `get_coverage` does not consume Free-tier requests.
2. **Choose the right tool:**
   - `search_foreclosures` — filter upcoming auctions by `county`, `metro`, `city`, `zip`, `address`, `sale_date` (`YYYY-MM-DD` or `YYYY-MM`), `sale_after`/`sale_before`, `min_value`/`max_value`, `min_equity`/`min_equity_percent` (paid plans), `max_loan`, `lender`, `trustee`, `added` (`today`/`week`), and `sort` (`sale_date`, `equity`, `value`, `newest`).
   - `get_property` — retrieve one property's full record by `id` from `search_foreclosures` (parties, original loan, equity estimate, recorded notice number, parcel, HOA/tax flags, status, and past auction outcomes). On a Free account, calling `get_property` uses one monthly reveal.
   - `get_changes` — poll new listings, recorded pre-sale activity (bankruptcy, liens, conveyances, trustee changes), postponements, and ids no longer in upcoming auctions since `since` (up to 31 days back). Pass `checked_at` from one response as `since` in the next.
3. **Keep calls tight:** use focused filters (`county`, `sale_date`, `page_size`) so Free accounts do not burn through their 10 monthly requests unnecessarily.

## Accuracy, Limits & Compliance Rules

- **Property search only:** never attempt to search by a person's name or use Fclosure data for credit, insurance, employment, housing/tenancy screening, collections, or background checks (not a consumer report under the FCRA).
- **Respect plan boundaries cleanly:** if a call hits a plan limit or paid-only filter (such as `min_equity` or sorting by `equity` on Free), explain the returned `plan_limits` factually without inventing prices or checkout links.
- **Link every property:** include each property's `fclosure.com` page URL from the tool output so the user can inspect map coordinates, comparable sales, rent estimates, building details, and the recorded Notice of Trustee's Sale PDF.
- **Remind before bidding:** Texas foreclosure auctions occur on the first Tuesday of each month (10 a.m.–4 p.m.) and sales are frequently postponed or cancelled up to auction morning. Always advise confirming status, payoff, and title with the trustee and county records before bidding.
