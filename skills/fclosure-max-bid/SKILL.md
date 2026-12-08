---
name: fclosure-max-bid
description: >-
  Calculate a conservative maximum courthouse bid for a Texas foreclosure
  property using Fclosure valuation and debt data. Use when the user asks what
  to bid at a Texas foreclosure auction, how to apply the 70% rule, or how to
  underwrite flip, BRRRR, or rental numbers on a foreclosure lot.
---

# Texas Foreclosure Max-Bid Underwriting

Compute a transparent, conservative courthouse max bid grounded in Fclosure property data and explicit user assumptions.

## Procedure

1. Pull the property record via `search_foreclosures` + `get_property` if the user named an address or property id and has not already supplied the numbers.
2. State clearly what Fclosure's numbers are and are not:
   - County appraisal / market value is a starting benchmark, **not** an inspected After-Repair Value (ARV).
   - Original loan amount is the principal on the recorded Deed of Trust or notice, **not** the lender's current payoff or opening credit bid (accrued interest, legal fees, escrow advances, and partial claims change the payoff).
3. Ask for or state explicit assumptions for any missing inputs:
   - Estimated ARV (defaulting to a range anchored to county appraisal only if the user asks for an illustrative calculation, clearly labeled as an estimate)
   - Estimated rehab budget (remembering courthouse auctions allow **no interior inspection**)
   - Carrying, closing, title/eviction, and financing costs (typically 8–12% of ARV for a flip)
   - Target margin (or standard 70%-of-ARV-minus-repairs rule as a baseline)
   - Senior liens or delinquent property taxes that survive the trustee's sale
4. Show the formula step by step:
   - `Max Bid = (ARV × Target Factor) - Estimated Rehab - Surviving Liens & Back Taxes - Eviction/Closing Buffer`
   - Show a sensitivity table (Low / Base / High rehab scenarios) so the bidder sees how interior unknowns move the ceiling.
5. Link the Fclosure property page and `/tools/max-bid` (`https://fclosure.com/tools/max-bid`) for interactive scenario tuning. Never promise returns or present underwriting math as financial or legal advice.
