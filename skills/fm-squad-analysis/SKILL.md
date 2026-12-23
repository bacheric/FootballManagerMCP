---
name: fm-squad-analysis
description: Review the user's Football Manager 27 first-team squad as a whole. Use to find tactical role gaps, excess depth, weak succession, contract or registration risks, and playing-time or morale issues.
---

# Analyse the squad

Load `get_tactics` and `get_squad_depth` for the active or requested setup. Read `get_squad` with season stats and contracts, and `get_fitness` for current availability. Define the scope if the user wants reserves, academy, or loan players to count. The first-team tools only establish the squad they return.

- Map starters and credible cover to actual roles in both phases. A versatile player can cover several positions, but count the player only once for a simultaneous absence or congested schedule. Separate a missing starter, inadequate cover, and a role where the same backup is needed elsewhere. Use `get_role_fit` when a proposed alternative depends on a different role.
- Test apparent excess against minutes, schedule, injuries, registration and tactical flexibility. Account for confirmed arrivals and departures in the relevant window. Treat roles with many low-minute options as a question to examine rather than automatically proposing sales.
- Check contracts, agreed versus actual playing time, promises and any explicit unhappiness. Use `get_player` on borderline cases. Report a missed playing-time promise or low morale under its actual label. Mark confirmed unhappiness only when FM reports it.
- Dynamics can inform exit or succession planning. Use a dedicated tool if available. In the local MCPFM setup, a read-only Bridge fallback is `http://localhost:5121/get?root=Human&base=Team&contexts=true&props=HierarchyTeamLeaders,HierarchyHighlyInfluential,HierarchyInfluential,HierarchyOther,SocialGroupList,MatchCohesionFeedback,ManagerialSupportFeedback`. Resolve references against `/squad?props=Name,UniqueId` on the same Bridge using the source record index. Use actual FM feedback and leave Dynamics unverified if it cannot be read.

Return a small depth map with the highest-priority gaps and places to trim. Flag named players needing a conversation, renewal or playing-time review when the evidence supports it. End with a ranked list of squad decisions. Answer in the user's language. This workflow leaves squad, training and transfer state untouched.
