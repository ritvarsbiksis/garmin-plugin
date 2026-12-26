---
name: garmin-activity-analysis
description: >-
  Analyze one Garmin workout in depth from the garmin MCP server: laps, pacing, heart rate and power zones, best efforts, aerobic decoupling, and comparison with similar workouts. Use when the user asks how a run, ride, swim or other session went, whether they paced it well or hit their intervals, why it felt hard, what to change next time, or to compare workouts. For sleep, recovery, daily or weekly questions, use garmin-mcp.
---

# Garmin activity analysis

Turn one recorded activity into a clear verdict backed by its own numbers. If a call fails on the API key, follow the Setup section of the `garmin-mcp` skill.

## Workflow

1. **Find it.** `garmin_search_activities` returns the newest first; filter with `activity_type`, `start`, `end`, `search` or `event_type`. If several fit the user's description, ask which one. Take its `activityId`.
2. **Get the overview.** `garmin_get_activity`: distance, time, heart rate, elevation, training effect, splits.
3. **Work out what the session was meant to be**, because that decides what matters:
   - Steady run or ride: pacing, heart rate drift, decoupling.
   - Intervals: consistency across work laps, and recovery between them. Call `garmin_get_activity_workouts` for the planned steps and targets; only activities that followed a structured workout have them.
   - Race: pacing by lap, best efforts, the fade at the end.
   - Easy or recovery: was it actually easy? Look at time in low zones.
4. **Read the laps.** `garmin_get_activity_laps`.
5. **Go deeper when the question needs it.** `garmin_analyze_activity` gives zones per lap, best efforts and decoupling. Add `include_series` only for questions about where in the session something happened; it is large.
6. **Compare when it helps.** Find two to four earlier sessions of the same type and similar distance with `min_distance` and `max_distance` (meters). Compare pace at similar heart rate, and mention differences in elevation. Temperature and terrain can explain a gap too.

Check `measurementSystem` in `garmin_get_profile` before showing pace and distance.

## Reading the numbers correctly

- **Decoupling** (`aerobic_decoupling`) is only meaningful for a steady effort. Intervals, hills and noisy open-water GPS distort it. Under about 5% usually reads as aerobically steady; positive means heart rate rose for the same output. The first 10 minutes are skipped as a warmup (`decoupling_skip_s`). If it comes back as `not_computed`, give the reason and don't estimate it.
- **Running cadence** in laps and series is strides per minute. Double it for steps per minute.
- **Lap intensity** says little unless the activity followed a structured workout. Laps of a second or two are usually a double button press; ignore them.
- **Zones** with `zones_from: "samples"`, or an `hr_source` of `"account"`, may use today's zone settings rather than those of the activity day. Mention it if a conclusion depends on the zones. `hr_s[0]` is time below zone 1.
- **Best efforts** never span a pause, so a run with stops can show slower efforts than its overall time suggests. They are the best within this activity, not personal records.
- **Multisport:** pass `sport` (for example `running`) to `garmin_get_activity_laps` and `garmin_analyze_activity`, because each leg is served the file of the whole event.
- **Swimming:** pace per 100 m is `avg_pace_s_per_km / 10`. Laps with `num_active_lengths` of 0 are rest.
- **Strength sessions** have sets, not laps, so the lap list is empty. Stay with the overview.
- **Imported activities** (for example from Strava) often hold a single lap. Say that lap analysis isn't possible.
- A field that is missing was not recorded. Don't fill it in.

## Answer format

Reply in the user's language, and keep it short unless they ask for everything:

1. **Verdict**: one or two sentences that answer the question.
2. **Evidence**: three to five numbers with units. Use a small table for laps or comparisons, and group the laps that tell the same story.
3. **Next time**: one concrete suggestion that follows from the evidence.

Separate what the data shows from what you infer. The data doesn't show how the user felt, slept or fuelled; ask, or check `garmin_get_day` for that date if recovery might explain the result.

## Safety

- `garmin_download_activity` saves a file on this machine. Use it only when the user asks for the file; the analysis tools read it in memory.
- Activity details can reveal where the user lives. Don't quote coordinates or publish them.
- Not medical advice. For chest pain, fainting or an abnormal heart rhythm, point the user to a clinician instead of interpreting the graph.
