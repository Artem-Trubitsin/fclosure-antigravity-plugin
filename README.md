# Fclosure

Texas foreclosure auction data from [Fclosure](https://fclosure.com), aggregated daily from county clerk public records across 145 of 254 Texas counties (~98% of statewide trustee's sale postings), inside Antigravity.

The plugin connects your agent to the hosted Fclosure MCP server (`https://fclosure.com/mcp`). With it you can:

- Check your account's covered counties and the next Texas first-Tuesday auction date
- Search upcoming Notices of Trustee's Sale by county, metro, city, ZIP, address, sale date, property value, loan amount, equity, lender, or trustee
- Inspect full property foreclosure records (parties, original loan, equity estimate, recorded notice number, parcel, HOA/tax flags, status, and past auction outcomes)
- Monitor what changed since a prior date (newly filed notices, recorded bankruptcy/lien/conveyance activity, postponements, and removed listings)

## Skills

The plugin includes four skills that teach the agent how to use Fclosure tools accurately. The agent loads them on demand when a request matches.

| Skill | What it covers |
|---|---|
| `fclosure` | The foundation: calling `get_coverage` first, choosing the right tool, respecting plan limits and non-FCRA rules, and linking every property back to its Fclosure page. |
| `fclosure-auction-day` | Building a clean first-Tuesday courthouse auction shortlist for a county or metro and checking `get_changes` for recent postponements or withdrawals. |
| `fclosure-property-analysis` | Deep-diving one property record with `get_property` (notice details, original loan vs. appraisal equity, lien/activity flags, prior postings, and verification steps). |
| `fclosure-max-bid` | Estimating a conservative maximum courthouse bid from Fclosure valuation and debt data with explicit rehab, holding, title, and lien-risk buffers. |

The server is strictly read-only. It cannot change your account, view payment details, or purchase anything.

## Sign-in

You sign in with your Fclosure account the first time the agent uses a Fclosure tool: Antigravity opens your browser to authorize it via OAuth 2.1. There is no API key to configure.

Don't have an account? [Create a free account](https://fclosure.com/register) (no card required): Free accounts include one Texas county you choose and 10 MCP requests a month (`get_coverage` is not counted). Paid Starter and Pro plans remove the monthly request limit and unlock metro or statewide coverage and dollar equity figures.

## Data & Permitted Use

- Property search only — there is no search by a person's name.
- Public-record data for real estate research only; not a consumer report and not for credit, insurance, employment, housing/tenancy screening, collections, or looking up a person.
- Always confirm auction status, payoff, and title directly with the trustee and county records before bidding.

## Learn More

- [Fclosure AI Agents & MCP documentation](https://fclosure.com/ai-agents)
- [Fclosure Texas Foreclosures](https://fclosure.com/foreclosures)
- [Fclosure Methodology](https://fclosure.com/methodology)
- Questions or support: [support@fclosure.com](mailto:support@fclosure.com)
