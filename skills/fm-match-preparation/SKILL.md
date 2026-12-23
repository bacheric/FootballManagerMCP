---
name: fm-match-preparation
description: Prepare for an upcoming Football Manager 27 match using the user's opposition scout report, opponent team and player statistics, and own tactics and squad availability. Use for a pre-match briefing, recommended starting XI, tactical adjustments, or a match plan against a specific opponent.
---

# FM match preparation

Build a starting XI and a short match plan for the user's upcoming fixture. Use the user's language. A request for recommendations authorizes reading game data. Apply changes only when the user asks to make them.

## Confirm the fixture and read both sides

- Use `get_matches` to select the named or next fixture. Confirm date, competition and venue. If several fixtures fit and selection would affect the plan, ask which one.
- Read `get_opposition_report` for the user's actual scout assessment, key player, injuries and bans. Read `get_expected_lineup` and `get_expected_tactics` to see the predicted shape, roles and likely approach. The expected lineup can include players returning from injury. The team instructions from expected tactics describe the style preset. Treat actual behaviour as a separate question and recheck availability near kick-off.
- Use `get_team` for the opponent's season, venue split, recent results, regular starters and player stats. For an away fixture use the opponent's home split, and vice versa. Check sample size and competition scope before combining figures. `get_data_hub` adds league benchmarks where they matter. Use `get_player` for specific risks such as a forward's movement or a winger's pace. Work with visible scouting knowledge and label unavailable attributes.
- Read `get_tactics`, `get_fitness` and `get_squad_depth` for the user's active setup, injury risk and alternatives. If a change depends on an unverified role or setting, use `get_role_fit` or `get_tactic_options`. Own recent match data can resolve a close selection call. Matchday eligibility can depend on competition, registration and bans. When tools omit a relevant check, give a conditional selection.

## Build the plan

- Distinguish the scouts' observations, statistical patterns and your tactical inference. An empty strengths or weaknesses field means the report gives no entry. Venue-specific results and shot quality can qualify a style label. A handful of matches supports a working hypothesis.
- Identify who gives the opponent progression, who creates or finishes the most dangerous chances, and which route is plausible for the user's team to exploit. Support threat assignments with player roles and output. PPDA varies by venue and competition. Pressure triggers and specific buildup patterns need separate evidence or an in-match check.
- Keep the user's existing structure where it fits. Select eleven distinct players, assign roles for both phases when the plan depends on them, and explain the close calls. Weigh role fit, match readiness, workload and actual output. A high injury risk can coexist with good condition. Identify a replacement for a doubtful starter.
- Give two to four changes or retained team decisions, each tied to opponent evidence and a job for the user's players. Specify the relevant phase. Include early signals that would justify a change during the match. If evidence for a specific direction is limited, present a conditional adjustment rather than inventing a weakness.

## Deliver the briefing

Lead with the proposed approach, then the starting XI by unit. Explain the selection changes and opponent's main threats. Finish with tactical settings and one or two observable in-game triggers. Keep recommendations tied to the fixture and identify open availability checks. Keep this workflow read-only unless the user asks to apply the plan.
