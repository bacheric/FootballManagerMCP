---
name: fm-recruitment-decision
description: Choose among Football Manager 27 recruitment candidates for a defined role and window. Use to rank a shortlist, compare a purchase with a loan or internal cover, and recommend a deal within transfer and wage constraints.
---

# Decide whom to recruit

Establish the role, window, urgency and intended playing time. Use `get_tactics` and `get_squad_depth` to identify the internal option. Confirm the selected list with `get_scouting` before using `get_scouted_players` with source `shortlist`. This reads the active filtered table. If the named list is not selected, ask the user to select it or use an explicitly agreed alternative source. Do not silently use a different list or alter search filters. State how many candidates were evaluated when the visible table and header differ.

- Read the available latest scout reports, then `get_player` for candidates whose fee, contract, availability or role could change the decision. Compare all relevant candidates on the same criteria, including minutes and competition context, recruitment timing and registration. Treat missing scouting data as uncertainty. Check arranged transfers and loan end dates separately from general interest labels.
- Use `get_finances` for actual room and distinguish remaining transfer budget from projections or club balance. Separate current wages from committed wages. Determine the room after commitments using amounts in the same currency and period, and check wages for the intended squad status and direct peers. Account for known arrivals without double-counting contracts already included. Show fee, wages and likely one-off costs separately.
- Prefer `transferBudgetDisplay` and FM's formatted wage fields when quoting amounts. If `get_finances` is unavailable and the local bridge is reachable, its default read-only URL is `http://localhost:5121/get?root=Human&base=Club&props=TransferBudget,WageBudget,CurrentWageSpending,CommittedWageSpending,RemainingWageBudget,WagesData`. Under `WagesData`, use the formatted total budget and committed total to assess the room after commitments. Raw budget numbers are in GBP while display fields follow FM's settings. Compare like units and ask for the displayed amount if a currency or period mismatch would change the advice.
- Compare purchase, loan and keeping the internal option, where each is realistic. A favourable scout report is evidence for prioritising a candidate. It does not confirm that the player or club would agree to the proposed deal.

Give one recommendation, a realistic fallback, and a walk-away fee and wage when the evidence allows them. Explain the closest trade-offs and what to verify before committing. Distinguish budget snapshots from terms you would offer. Answer in the user's language. This workflow reads and recommends. It does not make an offer or change a shortlist.
