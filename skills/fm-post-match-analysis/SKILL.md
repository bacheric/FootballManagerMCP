---
name: fm-post-match-analysis
description: Analyse a completed Football Manager 27 match from the user's save. Use for a post-match debrief, explaining a result, assessing player or substitution impact, or turning match evidence into decisions for the next game or training week. Use the match-preparation workflow for upcoming fixtures.
---

# FM post-match analysis

Use the completed match to explain the result, assess what worked and propose concrete follow-up. Answer in the user's language. This skill reads game state and gives advice. A request to review a match does not authorize applying changes.

## Load the right match

- If the user gave a match date, call `get_match` with that date (`yyyy-MM-dd`). Otherwise use `get_matches` and select the most recent completed competitive fixture or the one matching the user's opponent, competition and venue. Request friendlies if relevant. If more than one fixture matches and the choice would change the answer, identify the candidates and ask which one they mean.
- Check the returned opponent, date and result. An upcoming fixture can return a summary without match data. An in-progress fixture calls for live analysis with `get_live_match`.
- Use the football-manager MCP tools when connected. With this project's local API running, the same read-only data are available at `http://localhost:5120/api/v1/matches` and `http://localhost:5120/api/v1/matches/{date}`. The match list takes `includeFriendlies=true`. If both paths are unavailable, work from any match data the user supplies and identify the missing evidence.
- Start with the one match. Pull comparable fixtures only when testing a recurring pattern. Use `get_tactics` or `get_fitness` when a proposed next step depends on the current squad or tactic. Label current data as current. A slot or its settings can change between the match and the review.

## Interpret the evidence

- Reconstruct the turning points from goals, red cards and substitutions. Note score state when evaluating a change. Describe a player's direct contribution when the event records it. Use timing alone as a clue when evaluating the effect of a substitution or tactical adjustment.
- Compare chance quality and volume for both sides. Use non-penalty xG when available to see how penalties influenced the totals. Non-penalty xG can still include set pieces. Separate box access and shot selection from finishing, and pick the underlying numbers that help explain the match. Avoid judging control from possession alone or turning single-match finishing into a stable trait.
- Read player performance in the role and minutes actually played. Pair ratings with relevant actions or events. Keep inferred positions, simultaneous changes marked `uncertain`, and the player's documented contribution distinct.
- When `tacticalChanges`, `tacticWatchedFrom` and `tacticWatchedUntil` are present, limit claims about changes to the observed interval. An empty change list means the watcher detected no changes during that interval. If the field is absent, describe the starting shape and documented events. `lineupRearranged` can indicate rearranged starters but cannot identify which settings changed. Compare `spells` only with their duration and score state in mind. The starting shape alone cannot identify a saved tactic slot.
- Use FM's `analysis` when provided and attribute its observations to FM. Values may cover different events or units. If a distinction matters, keep each metric as labeled. Omit unsupported claims about zones, individual errors or team instructions when the data lack that detail.

## Assess individual performances

- Identify standout performances and players who struggled, typically up to four in each group. Start with FM's ratings, then assess each performance against the player's match role, minutes and score state. Inspect the lineup before writing any individual judgment.
- For each player discussed, give their role or position, rating, relevant minutes, and the actions that support the assessment. Use goals and assists with chance quality for attackers, progression and chance creation for creators, and duels, interceptions or distribution for defensive roles. A low rating is a reason to check the match evidence.
- Include decisive substitutes and strong contributions without a goal or assist. Compare players sharing a position when it clarifies what changed, while accounting for different minutes and match states. Flag noteworthy mixed performances such as solid interceptions alongside poor aerial results.
- Explain the observed footballing reason for each assessment without guessing how FM calculated its rating. Attribute a specific goal or error to a player only when the event data or supplied replay supports it. When poor output could reflect limited service, instructions or individual execution, state what the evidence can establish and what a replay would clarify.

## Deliver the debrief

Lead with the result, the main explanation and the turning point. Use a short scoreline and stat comparison when it conveys the evidence clearly. Then explain what worked and what needs attention. Include a short player section with standouts and underperformers, giving the evidence behind each assessment. End with one or two prioritized follow-ups tied to observed evidence, such as a match clip to inspect, a training emphasis or a small tactical change to try. If the evidence only warrants monitoring, say what would confirm the pattern in the next match.
