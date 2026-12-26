# garmin-plugin

A Claude Code plugin marketplace with one plugin, **`garmin`**. It connects Claude to your Garmin Connect account and adds
two skills for reading the data well.

> **Unofficial project, official API.** Neither this plugin nor the MCP server it runs is made by Garmin. The server,
> [`garmin-personal-mcp`](https://pypi.org/project/garmin-personal-mcp/) by Mason Levy, uses Garmin's official
> [Personal API](https://developer.garmin.com/gc-developer-program/personal/personal-api): read-only, with a key you can
> revoke, and without your Garmin password.

## What's included

| Component | What it does |
|---|---|
| **`garmin`** MCP server | 30 tools for sleep, HRV, Body Battery, stress, heart rate, weight, nutrition, VO2 max, activities and more. Pinned to `garmin-personal-mcp==0.6.0`. |
| **`garmin-mcp`** skill | Everyday questions: last night's sleep, HRV trends, a weekly summary, whether to train hard today. Also guides setup. |
| **`garmin-activity-analysis`** skill | One workout in depth: laps, pacing, zones, best efforts, aerobic decoupling, comparison with similar sessions. |

Once installed, the skills are namespaced as `garmin:garmin-mcp` and `garmin:garmin-activity-analysis`. Claude picks them
up on its own when a question fits.

## Install

You need [uv](https://docs.astral.sh/uv/getting-started/installation/), which downloads and runs the server.

1. Create a key in Garmin Connect under
   [Settings > Personal API](https://connect.garmin.com/app/settings/personalApiToken). Garmin shows it only once.
2. Inside Claude Code, add the marketplace and install the plugin:

   ```text
   /plugin marketplace add /path/to/garmin-plugin
   /plugin install garmin@garmin-skills
   ```

   Once the repo is on GitHub, replace the path with `ritvarsbiksis/garmin-plugin`.
3. Paste the key when Claude Code asks for **Garmin Personal API key**. If it doesn't ask, for example after installing from
   a shell, run `/plugin configure garmin@garmin-skills`. Don't paste the key into the chat.

## Try it

- "How did I sleep last night?"
- "Is my HRV trending down this month?"
- "Should I train hard today?"
- "Did I pace my last long run well?"
- "Compare my last three interval sessions."

## Your data

- The server runs on your machine and talks only to Garmin.
- Claude Code keeps the key in its credential store, not in `settings.json` or in this repo.
- What the tools return goes into your Claude session.
- The one tool that writes anything, `garmin_download_activity`, saves an activity file to `~/Downloads/garmin`.

## Limits

- Garmin's **Training Readiness** score and **Training Status** aren't available through this server. When you ask about
  readiness, Claude gives its own estimate from sleep, HRV, Body Battery, resting heart rate and recent training, and says
  that it is an estimate.
- The data is for reflection and planning, not medical advice.

## Troubleshooting

| Problem | Fix |
|---|---|
| Garmin rejected the key, or it expired | Create a new key, then save it with `/plugin configure garmin@garmin-skills`. Running `garmin-personal-mcp auth`, as the error suggests, doesn't help here: the plugin's key takes precedence. |
| The server doesn't start | Check that `uvx --version` works. The first start is slower because it downloads the package. |
| `no_data` | Nothing was recorded for that date yet, or your device doesn't measure it. |
| Every Garmin tool appears twice | You also have the server added by hand. Remove one, for example with `claude mcp remove garmin`. |

## Layout

```
.claude-plugin/
  marketplace.json      # marketplace "garmin-skills"
  plugin.json           # plugin "garmin", its API key option and the MCP server
skills/
  garmin-mcp/SKILL.md
  garmin-activity-analysis/SKILL.md
```

To check changes, run `claude plugin validate . --strict`. When you raise the server version in `plugin.json`, check that the
tools named in the skills still exist.

## License

MIT, see [LICENSE](LICENSE). The `garmin-mcp` skill is adapted from
[davidmosiah/garmin-mcp](https://github.com/davidmosiah/garmin-mcp) under its own
[MIT license](skills/garmin-mcp/LICENSE). `garmin-personal-mcp` is MIT-licensed and downloaded from PyPI, not included here.
Garmin and Garmin Connect are trademarks of Garmin Ltd. or its subsidiaries.
