# Routine Template — Run the Autopilot Weekly

Claude Code can't create routines for you (routines live in the Claude routines UI). But the wizard prints a copy-pasteable prompt and walks you through setup.

---

## What to paste into the routine

**Routine name:** `Meta Ads Autopilot — Weekly`

**Schedule (cron):** `0 9 * * 1` — every Monday at 9:00 AM your local time

**Prompt to paste:**

```
Run the meta-ads-autopilot skill end-to-end.

Steps:
1. Sweep last week's testing campaign — promote ads under target CAC, kill ads over kill-threshold spend with zero conversions
2. Pull last 30 days of ad account performance
3. Scrape competitors' longest-running ads from Meta Ad Library
4. Generate 10 new ad concepts (3 doubling down on winners, 3 inspired by competitor longest-runners, 2 new psychology pillars, 2 wildcards)
5. Generate images for all 10
6. Launch all 10 into the testing campaign in paused state, then un-pause as a batch
7. Log the run and post a summary

Read all config from the skill's config.json. Don't ask me any questions — run fully automated. If anything fails, log it and continue with whatever succeeded.
```

---

## How to set this up (community walkthrough)

### Option A — Run a routine (automated, weekly)

1. Open Claude Code and go to the routines panel (or visit https://claude.ai/code and click **Routines** in the sidebar)
2. Click **New routine**
3. Name it `Meta Ads Autopilot — Weekly`
4. Schedule: `0 9 * * 1` (Monday 9am) — adjust to your timezone
5. Paste the prompt above into the routine prompt field
6. Make sure the routine has access to:
   - The `meta-ads-generator` skill (your skill folder)
   - Your image backend (Higgsfield MCP, kie.ai key, etc.)
   - Meta Ads MCP **or** the `meta` CLI on PATH
   - Bash, Read, Write, WebFetch (default tools)
7. Save. Click **Run now** once to test the first run end-to-end before letting it run autonomously next Monday.

### Option B — Run the skill manually whenever you want fresh creatives

Skip the routine. Just type `/meta-ads-autopilot` in Claude Code whenever you want a fresh batch. The skill will:
- Run the same loop
- Show concepts + image previews in chat
- Ask "launch all 10 to testing campaign?" before doing it

You stay in control, but you give up the hands-off weekly cadence.

---

## Cron quick reference

| Schedule | Cron |
|---|---|
| Every Monday 9am | `0 9 * * 1` |
| Every weekday 9am | `0 9 * * 1-5` |
| Every other Monday 9am | not native cron — use a routine that runs weekly + a config flag |
| First of the month 9am | `0 9 1 * *` |

---

## Sanity check before going hands-off

Before you let the routine run unattended, do these once manually:

1. Run `/meta-ads-autopilot` interactively
2. Confirm Step 0 sweep reads your testing campaign correctly
3. Confirm Step 5 launch creates ads in **paused** state and un-pauses cleanly
4. Spot check one launched ad in Meta Ads Manager — image quality, copy, targeting all correct
5. Wait one week, check the sweep promotes/kills the right ads

Only after that, enable the routine. Robots are fine. Robots running on a misconfigured campaign for 4 weeks before you notice is expensive.
