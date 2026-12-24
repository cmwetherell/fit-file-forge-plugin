# Fit File Forge for Claude

Compare your Garmin runs, check your cycling power or break a swim into work and rest intervals in Claude. Start with your own training history. You can also describe a structured workout, review the steps and send it to Garmin Connect after you confirm.

## Connect and ask your first question

1. Open [Fit File Forge in Claude](https://claude.ai/directory/fit-file-forge), choose **Connect**, sign in to Fit File Forge and choose your permissions. Activity access is enough to compare recorded laps.
2. To import new activities, link Garmin Connect to Fit File Forge and enable activity sharing. Sync requires access through your plan or an eligible first look. You can read previously imported activities on every plan.
3. Try **“Compare my last two long runs.”** Ask for distance, pace and elevation gain before drawing conclusions. If you have only one run, ask for its lap splits instead.

## Build a workout

With a plan that includes building and sending, try “Build 6 × 800 m at 5K pace with 80-second jogs for Thursday. Show me the steps first.” Check the date, units and recovery. Confirm the send only when the workout looks right, then sync your watch.

## Optional setup for the plugin or Claude Code

The hosted connector works on its own. The plugin adds skills for reviewing a session and planning a week. If you installed the plugin, connect Fit File Forge from its Connectors tab. You only need one connection.

For a custom connector, use `https://mcp.fitfileforge.com/mcp`. In Claude Code, run the following command.

```sh
claude mcp add --transport http fit-file-forge https://mcp.fitfileforge.com/mcp
```

## Data

The plugin's connector talks to `mcp.fitfileforge.com` on your behalf after you sign in and agree to share. It returns your training summaries, laps and splits, the metrics Fit File Forge computes (fitness and form, time in zones, best efforts, race predictions), your planned workouts, and, if you allow it, a cleaned time series of heart rate, pace, power, cadence and elevation. It never returns GPS locations, the original activity files, or health data such as sleep or HRV, which Fit File Forge does not collect. What Claude receives is handled under Anthropic's terms and your Claude settings. Disconnect any time in Claude or in Fit File Forge → Settings → Connected apps.

- Privacy policy: https://www.fitfileforge.com/privacy
- Terms: https://www.fitfileforge.com/terms
- Setup and FAQ: https://www.fitfileforge.com/ai
- Support: https://www.fitfileforge.com/feedback · support@fitfileforge.com

Garmin and Garmin Connect are trademarks of Garmin Ltd. or its subsidiaries. Fit File Forge is not sponsored or endorsed by Garmin. Training information is informational, not medical advice.

## License

MIT, see [LICENSE](LICENSE).

## Repository contents

Claude loads `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` and `assets/`. The root `plugin.json`, `mcp.json` and `chatgpt/` are the same plugin packaged for ChatGPT; Claude does not load them. The plugin runs nothing locally and connects only to `https://mcp.fitfileforge.com/mcp`.
