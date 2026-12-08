---
name: fclosure-property-analysis
description: >-
  Inspect a single Texas foreclosure property record in depth using Fclosure
  get_property. Use when the user asks to analyze a specific address, check a
  foreclosure notice's loan, equity, parties, prior postings, or pre-auction
  due-diligence risks.
---

# Single-Property Foreclosure Due Diligence

Review one Texas foreclosure property thoroughly before an investor spends time on drive-by inspection or title abstracting.

## Procedure

1. If you only have an address, call `search_foreclosures` with `address` (number and street; never a person's name) and `county` if known to locate the exact property `id`.
2. Call `get_property` with that `id`. Note that on a Free account each `get_property` call uses one of the monthly property reveals, so confirm before opening many properties at once.
3. Organize the due-diligence brief into six factual sections — never invent missing fields:
   - **Sale & Notice:** address, county, sale date, notice type (`foreclosure` vs. `pre-foreclosure`), recorded notice instrument number, and current status.
   - **Valuation & Debt:** county appraisal / market value, original loan amount (noting whether it is original principal, not current payoff), and estimated equity spread.
   - **Parties:** borrower, current lender/mortgagee, and substitute trustee (where returned by the plan).
   - **Risk Signals:** HOA or tax lien flags, prior auction postings (repeat filings), bankruptcy or recorded activity events, and past auction outcomes if applicable.
   - **What to Check on the Web Page:** link the Fclosure property URL for map coordinates, building specs (beds/baths/sqft), nearby comps, rent estimate, and the recorded Notice of Trustee's Sale PDF.
   - **Mandatory Verification Before Bidding:** confirm the foreclosing lien is first position (not a junior mortgage or HOA lien), check delinquent property taxes and municipal/code liens, verify occupancy from the street without trespassing, and confirm with the trustee that the sale has not been postponed or cancelled.
