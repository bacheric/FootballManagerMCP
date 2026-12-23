---
name: fm-own-player-analysis
description: Analyse one player in the user's Football Manager 27 squad. Use for his tactical role, match output, development, fitness, playing time, or first-team prospects.
---

# Analyse an own player

Resolve the player to the correct club and squad via `get_squad`. If names are ambiguous, distinguish them by club, position and FM ID before analysing. Use `get_player` for competitive minutes, performance, visible attributes, contract and squad status. Read the current tactic and use `get_role_fit` in the relevant positions and phases when recommending a role. Do not equate the profile's best role with fit in the active tactic.

- Assess contribution against the player's actual role and minutes. Look at decisions that matter for that role. A few starts, a substitute spell, and a seasonal total answer different questions. Use `get_matches` and selected `get_match` calls when specific performances matter. Distinguish the role played in those matches from today's setup.
- Use `get_training` for current focus, role, intensity and training rating. Use `get_fitness` when workload, injury or readiness affects the advice. A training snapshot supports a development recommendation. To claim improvement or decline, use comparable dated evidence or state that the trend is unknown.
- Compare agreed and actual playing time from squad status. Separate a playing-time shortfall, an open promise and explicitly reported dissatisfaction. Check the context of loans, recovery or a recent change in role before drawing conclusions.

Lead with the player's best current use, supported by concrete evidence. Give a practical development priority or playing-time decision, and name what to review after a sensible run of matches. Answer in the user's language. This skill reads and advises. Applying any change is a separate request.
