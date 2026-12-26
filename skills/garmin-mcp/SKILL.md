---
name: garmin-mcp
description: >-
  Read the user's Garmin sleep, HRV status, Body Battery, stress, heart rate, steps, weight, VO2 max and activities through the garmin MCP server. Use when the user asks about Garmin data, how they slept or recovered, HRV, Body Battery, training readiness or training status, a day or week summary, or whether to train hard today, and when the Garmin connection or API key needs setting up. For a detailed breakdown of one workout, use garmin-activity-analysis.
---

# Garmin

The `garmin` MCP server is the `garmin-personal-mcp` PyPI package, run locally through `uvx`. It reads the user's own Garmin Connect account through Garmin's official Personal API with a revocable API key. It cannot change anything in the account, and it never needs the Garmin password.

## Workflow

1. Call the tool that fits the question (table below). There is no need to test the connection first; if a call fails on the API key, go to [Setup](#setup).
2. Before quoting distances, weights or paces, check `measurementSystem` with `garmin_get_profile`, once per conversation.
3. Lead with the answer to the user's question, then the two or three numbers that support it, with dates. Reply in the user's language.
4. Say when data is missing or stale instead of filling gaps. Never invent sample values, even to show what an answer would look like.

## Choosing a tool

| Question | Tool |
| --- | --- |
| How is today, or how was a given day? | `garmin_get_day` |
| How did I sleep last night? | `garmin_get_sleep` |
| How was my week? | `garmin_get_daily_summaries`, `garmin_get_sleep_summaries`, and `garmin_search_activities` with `start` |
| Is my HRV or sleep trending up or down? | `garmin_get_hrv_summaries`, `garmin_get_sleep_summaries` |
| Trend in one daily metric | `garmin_get_steps`, `garmin_get_stress`, `garmin_get_hydration`, `garmin_get_body_battery` |
| Resting heart rate, blood oxygen | `garmin_get_heart_rate`, `garmin_get_spo2` |
| Fitness level | `garmin_get_vo2_max`, `garmin_get_fitness_age` |
| Weight, food | `garmin_get_weight`, `garmin_get_weight_goals`, `garmin_get_food_log` |
| Which workouts did I do? | `garmin_search_activities` |

`garmin_get_daily_summaries` returns 1-2 KB per day, so for a month or more prefer the single-metric tools. Fetch menstrual cycle data (`garmin_get_menstrual_cycle`, `garmin_get_menstrual_day`) only when the user asks about it.

## Reading the data

- Dates are `YYYY-MM-DD`. Range tools default to the 7 days ending today.
- Sleep and HRV belong to the morning the user woke up: last night is today's date.
- Weights are in grams, distances in meters, durations in seconds. Convert them for the user.
- `{"no_data": ...}` means nothing was recorded yet or the device doesn't measure it. In `garmin_get_day`, a section can be `null`, `[]` or `{"error": ...}` while the others are fine.
- Today's totals are partial until the day ends. Don't compare them with full days as if they were complete.
- Judge HRV against the user's own baseline band and status, not against other people's numbers.

## "Should I train hard today?"

This server has no tool for Garmin's Training Readiness score or Training Status. Say so if the user asks for them, and point to the watch or the Garmin Connect app for the official value. Then offer your own estimate, labelled as yours:

1. `garmin_get_day` for today: last night's sleep, HRV status, Body Battery and stress.
2. `garmin_get_hrv_summaries` for the last 7 days: is HRV inside the baseline band?
3. `garmin_get_heart_rate`: resting heart rate against its 7-day average.
4. `garmin_search_activities` with `start` 7 days ago: how hard and how recent the last sessions were.

Give one verdict (hard, easy or rest), the signals behind it, and any signal that points the other way. Don't invent a numeric score. If most signals are missing, say that the data can't settle it.

## Setup

The user does this themselves, outside the chat:

1. Install [uv](https://docs.astral.sh/uv/) if `uvx --version` fails.
2. Create a key in Garmin Connect under [Settings > Personal API](https://connect.garmin.com/app/settings/personalApiToken). Garmin shows it once.
3. Paste it into this plugin's **Garmin Personal API key** option: run `/plugin configure garmin@garmin-skills` in Claude Code. Then start a new session or run `/reload-plugins`.

If a tool reports a missing, empty, rejected or expired key, repeat steps 2 and 3. The server's own error text suggests `garmin-personal-mcp auth`; that does not help here, because the plugin's key takes precedence over the key file that command saves.

HTTP 429 means Garmin is rate limiting: wait a minute, then retry once. Errors about reaching Garmin are network problems, not key problems.

## Safety

- Never ask the user to paste an API key, password or MFA code into the chat. If they do paste a key, tell them to delete it in Garmin Connect and create a new one.
- `garmin_download_activity` is the only tool that writes anything: it saves a file on this machine. Use it only when the user asks for the file.
- This is health data. Don't send it to other services or write it to files unless the user asks.
- Not medical advice: the data supports personal reflection and planning, not diagnosis or treatment. Point the user to a clinician for symptoms, medication or anything urgent.

## Attribution

Adapted from the [garmin-mcp skill](https://github.com/davidmosiah/garmin-mcp/blob/5ab3de312f3bde21506a2c262243401f53722579/agent-plugin/skills/garmin-mcp/SKILL.md) by David Mosiah (MIT, see [LICENSE](LICENSE)). The original targets a different server, `garmin-mcp-unofficial`; the tools, setup and readiness guidance here were rewritten for `garmin-personal-mcp`.
