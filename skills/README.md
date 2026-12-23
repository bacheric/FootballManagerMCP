# Football Manager skills

These skills use the `football-manager` MCP server to analyse your active FM27 save. First follow the [project setup](../README.md#setup) and [connect your MCP client](../README.md#7-connect-your-ai-client). With the game and API running, ask the client to call `get_status` and confirm it returns the expected club and in-game date.

| Skill | When to use it | Main MCP tools |
| --- | --- | --- |
| [`fm-match-preparation`](fm-match-preparation/SKILL.md) | Pick a starting XI and prepare a plan against the next opponent. | `get_matches`, `get_opposition_report`, `get_expected_lineup`, `get_expected_tactics`, `get_team`, `get_tactics`, `get_fitness`, `get_squad_depth` |
| [`fm-post-match-analysis`](fm-post-match-analysis/SKILL.md) | Explain a result and assess individual performances. | `get_matches`, `get_match` |
| [`fm-own-player-analysis`](fm-own-player-analysis/SKILL.md) | Assess a player's role, playing time and development. | `get_squad`, `get_player`, `get_tactics`, `get_role_fit`, `get_training`, `get_fitness` |
| [`fm-transfer-target-analysis`](fm-transfer-target-analysis/SKILL.md) | Assess one named transfer or loan target. | `get_player`, `get_tactics`, `get_squad_depth`, `get_finances` |
| [`fm-squad-analysis`](fm-squad-analysis/SKILL.md) | Find gaps, excess depth, or playing-time and contract issues. | `get_squad`, `get_tactics`, `get_squad_depth`, `get_fitness`, `get_player` |
| [`fm-recruitment-decision`](fm-recruitment-decision/SKILL.md) | Rank candidates or compare a signing with internal cover. | `get_scouting`, `get_scouted_players`, `get_player`, `get_finances`, `get_tactics`, `get_squad_depth` |

## Install in Codex or Claude Code

Run the following PowerShell block from the repository root. This installs the six skills for your Codex user. To install them for Claude Code instead, set `$skillRoot` to `Join-Path $env:USERPROFILE '.claude/skills'`. Rerunning the block updates the six installed `SKILL.md` files, so back up any personal edits first. [Claude Code skill documentation](https://code.claude.com/docs/en/skills)

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.agents/skills'
$skillNames = @(
    'fm-match-preparation'
    'fm-post-match-analysis'
    'fm-own-player-analysis'
    'fm-transfer-target-analysis'
    'fm-squad-analysis'
    'fm-recruitment-decision'
)

foreach ($skillName in $skillNames) {
    $destination = Join-Path $skillRoot $skillName
    New-Item -ItemType Directory -Path $destination -Force | Out-Null
    Copy-Item -LiteralPath "skills/$skillName/SKILL.md" -Destination $destination -Force
}
```

For a Codex installation scoped to one workspace, set `$skillRoot` to `Join-Path (Get-Location) '.agents/skills'` from that workspace and use the absolute path to the skill files as the source. Pick one install location to avoid duplicate skill entries.

Start a new session if your client does not pick up the skills. In Codex, select `fm-post-match-analysis` from the skill picker if available or name it explicitly. Try asking “Use `fm-post-match-analysis` to review my last competitive match and explain the standout and weakest performances.” The assistant should identify the fixture from FM before giving its assessment. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

To update, pull the latest maintained branch and rerun the copy block from the repository root.
