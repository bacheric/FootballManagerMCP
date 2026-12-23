---
name: fm-transfer-target-analysis
description: Assess one named transfer or loan target in the user's Football Manager 27 save. Use for a scouting verdict, proposed role, comparison with an internal option, deal feasibility, or a recommendation about more scouting.
---

# Analyse a transfer target

Confirm identity and club from the user's shortlist, the scouting results or another accessible FM record. Use `get_player` for the latest scout report, visible attributes, season statistics, current contract, loan and transfer status. Use `get_tactics` and `get_squad_depth` when the required role or internal comparison is unclear. Compare the candidate with the current starter or realistic alternative in the role requested, in both phases when relevant.

- Separate performance from projection. Use minutes and competition context for per-90 comparisons. Treat a scout's potential range or masked attribute as uncertainty. Compare role-relevant traits and visible attributes. An opponent profile or scout's best role is useful evidence, but it does not supply a tested role-fit score in the user's team.
- Check current club and parent club, contract expiry, existing loan, arranged move, expected transfer and loan interest, fee estimate, and wage demands. FM's market valuation, the player's current salary and the terms of a proposed deal are separate figures. Identify which costs and eligibility checks remain open, particularly clauses, registration and work permits where relevant.
- If the user asks whether the deal fits today, check `get_finances` and available wage structure before claiming affordability. Keep wage periods and currencies explicit. An estimate, older scouting report or uncertain budget supports a conditional verdict.

Return the role and squad fit, expected deal, decisive risks, and a verdict such as pursue, scout further, consider a loan, or pass. This is a one-player assessment. For a choice among candidates under a shared budget, use the recruitment decision workflow. Answer in the user's language and keep live game actions separate from analysis.
