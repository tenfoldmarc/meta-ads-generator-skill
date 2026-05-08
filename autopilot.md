# Meta Ads Autopilot — Weekly Loop

This is the automated loop. It runs end-to-end with no human approval steps so it can be triggered manually OR by a Claude routine on a cron schedule.

**Trigger:** user says `/meta-ads-autopilot` or `run my meta ads autopilot` — or a routine fires this prompt automatically.

**Difference vs the manual generator:** no concept-approval pause. The loop generates concepts, generates images, and launches them straight into a creative testing campaign. Winner promotion runs at the start of each loop (see `promote-winners.md`).

---

## Pre-flight

1. Read `config.json`. If `autopilot` block is missing, stop and tell the user to run `/meta-ads-generator setup` (the autopilot section).
2. Verify the Meta backend works:
   - If `meta_backend: "mcp"` → confirm `mcp__meta-ads__*` tools are available in this session
   - If `meta_backend: "cli"` → run `meta whoami --json` via Bash, expect a successful response
   - If neither works → stop, tell the user to re-run setup so the wizard can fix Meta auth

---

## Loop steps

### Step 0 — Sweep last week's testing campaign

Run `promote-winners.md` first. This:
- Pulls last 7 days of stats from `testing_campaign_id`
- Promotes any ad with CAC ≤ `promote_threshold_cac` to `main_campaign_id`
- Pauses anything that spent ≥ `kill_threshold_spend` without converting
- Logs the sweep to `<output>/autopilot-log/<date>-sweep.md`

### Step 1 — Pull own performance

Last 30 days from `meta_ad_account_id`:
- Top 5 ads by ROAS / lowest CAC
- Bottom 5 ads (high spend, low conversion)
- Format diversity: which formats are working (static / carousel / video)

Save to `<output>/autopilot-log/<date>-own-perf.md`.

### Step 2 — Scrape competitors (longest-running ads)

For each handle in `config.competitors`:
- Hit Meta Ad Library: `https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&search_type=page&view_all_page_id=<page_id>`
- Pull ads sorted by start date ascending — longest-running ads at the top (these are their winners; nobody runs a loser for 60+ days)
- Capture: hook text, headline, primary image URL, days running, format

If the user has the `competitive-ads-extractor` skill installed, prefer that. Save raw to `<output>/autopilot-log/<date>-competitors.md`.

### Step 3 — Generate 10 ad concepts

Synthesize own performance + competitor patterns into **10 new concepts**. Mix:
- 3 concepts that double down on the brand's current top angle
- 3 concepts inspired by competitor longest-runners (different angle, same brand voice)
- 2 concepts testing a new psychology pillar
- 2 wildcards (format swap, big claim, contrarian hook)

Each concept: hook, headline, subhead, CTA, visual direction. Same shape as the manual generator's Step 4.

Save to `<output>/autopilot-log/<date>-concepts.md`. **Do NOT pause for approval** — autopilot is hands-off by design.

### Step 4 — Generate images

Read `config.backend` and follow the matching `backends/*.md`. **One image generation call at a time.** All 10 concepts → 10 images.

Save to `<output>/autopilot-log/<date>-creatives/`.

### Step 5 — Launch testing campaign

For each of the 10 creatives, create one ad in `testing_campaign_id`:

**If `meta_backend: "mcp"`:**
- Use `mcp__meta-ads__*` tools to upload image and create ad
- Daily budget per ad set = `daily_test_budget / 10` (split evenly)
- Use existing testing campaign's audience + placements (don't recreate from scratch)

**If `meta_backend: "cli"`:**
- Use `meta` CLI commands. Reference the user's Meta Ads CLI install at `/Users/marc/.local/bin/meta` if available, or whatever path the wizard saved.
- `meta ad create --campaign <testing_campaign_id> --image <path> --headline "..." --primary-text "..." --json`

All ads launch in **paused** state by default. Final step un-pauses them as a batch — protects against half-launched campaigns if something fails midway.

### Step 6 — Log and notify

Write `<output>/autopilot-log/<date>-launch.md` with:
- 10 ad IDs created
- Promoted/killed ads from Step 0
- Total weekly testing budget allocated
- Link to Meta Ads Manager

If the user has Slack MCP configured, post a summary to their default channel. If not, just print the summary in the chat.

---

## Failure handling

- **Image gen fails on one of 10:** retry once, then skip. Don't block the whole run.
- **Meta launch fails on one of 10:** retry once, then skip and log the error.
- **Meta auth dies mid-run:** stop, log everything completed so far, alert user.
- **Sweep fails:** still continue with new ad generation. Don't let a sweep error block fresh creatives.

The autopilot favors **partial success over no success.** A 7/10 ad week is better than 0/10.

---

## Manual mode

If the user runs `/meta-ads-autopilot` interactively (not from a routine), behavior is identical except:
- After Step 4, show concepts + image previews in chat before Step 5
- Ask "launch all 10 to testing campaign? [y/n]" — wait for confirmation
- If `n`, save creatives to disk and exit without launching

This lets users use the autopilot pipeline manually for fresh creatives without committing to the launch.
