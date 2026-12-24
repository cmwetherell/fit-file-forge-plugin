# Fit File Forge for ChatGPT

Compare your Garmin runs, check your cycling power or break a swim into work and rest intervals in ChatGPT. Start with your own training history. You can also describe a structured workout, review the steps and send it to Garmin Connect after you confirm.

## Connect and ask your first question

1. Open [Fit File Forge in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac4370294108191bd78786b8081ccf6), choose **Connect**, sign in to Fit File Forge and choose your permissions. Activity access is enough to compare recorded laps.
2. To import new activities, link Garmin Connect to Fit File Forge and enable activity sharing. Sync requires access through your plan or an eligible first look. You can read previously imported activities on every plan.
3. Try **“Compare my last two long runs.”** Ask for distance, pace and elevation gain before drawing conclusions. If you have only one run, ask for its lap splits instead.

## Build a workout

With a plan that includes building and sending, try “Build 6 × 800 m at 5K pace with 80-second jogs for Thursday. Show me the steps first.” Check the date, units and recovery. Confirm the send only when the workout looks right, then sync your watch.

## Data

The plugin connects to `mcp.fitfileforge.com` on your behalf after you sign in and agree to share. It returns your training summaries, laps and splits, the metrics Fit File Forge computes (fitness and form, time in zones, best efforts, race predictions), your planned workouts, and a cleaned time series of heart rate, pace, power, cadence and elevation; you choose what to allow when you connect. It never returns GPS locations, the original activity files, or health data such as sleep or HRV, which Fit File Forge does not collect. What ChatGPT receives is handled under OpenAI's terms and your ChatGPT settings. Disconnect any time in ChatGPT or in Fit File Forge → Settings → Connected Apps.

- Privacy policy: https://www.fitfileforge.com/privacy
- Terms: https://www.fitfileforge.com/terms
- Setup and FAQ: https://www.fitfileforge.com/ai
- Support: support@fitfileforge.com

Garmin and Garmin Connect are trademarks of Garmin Ltd. or its subsidiaries. Fit File Forge is not sponsored or endorsed by Garmin. Training information is informational, not medical advice.

## License

MIT, see [LICENSE](LICENSE).
