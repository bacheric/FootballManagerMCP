# Fork maintenance

`maintained` is the default branch and the starting point for installations and changes to this fork. It starts from the original project's `main` and includes the six [Football Manager skills](skills/README.md), the fractional finance fix and the FM currency display fields. [Upstream](https://github.com/FootballManagerMCP/FootballManagerMCP) tracks the finance and currency changes in [PR #31](https://github.com/FootballManagerMCP/FootballManagerMCP/pull/31) and [PR #33](https://github.com/FootballManagerMCP/FootballManagerMCP/pull/33).

## Updating the fork

When upstream changes or FM ships an update, prepare the update on a branch off `maintained`. Fetch upstream `main` and merge it there. If a fix has landed upstream independently, review any overlap before merging the update into `maintained`.

Run `dotnet test tests/FootballManager.Tests`. After a game update, build the plugin against the current installation and its BepInEx interop assemblies. Smoke-test `get_status`, `get_finances`, `get_scouting`, and `get_match` against a loaded save with a completed match. Compare displayed amounts with the game. If tool names or response fields change, check the affected skills in the same update.

Keep save details, exported game data, personal paths and local notes out of commits and public examples.
