# Install — Meta Ads Generator + Autopilot

Two ways to use this skill:

1. **Manual generator** — drop in a product URL, get 4 finished ads. (Original behavior.)
2. **Autopilot** — weekly automated loop: scrapes competitors, reads your performance, generates 10 new ads, launches them in a testing campaign, promotes winners.

You can use either or both. Setup is shared.

---

## 1. Install the skill

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/tenfoldmarc/meta-ads-generator-skill meta-ads-generator
```

Restart Claude Code (or run `/reload`) so it picks up the new skill.

---

## 2. Run the wizard

In Claude Code, type:

```
/meta-ads-generator setup
```

The wizard will ask you, in order:

### Image backend
Pick one: Higgsfield MCP, kie.ai, OpenAI, or any OpenAI-compatible API.
- Higgsfield needs the [Higgsfield MCP](https://higgsfield.ai) installed in Claude Code first
- kie.ai is the easiest if you don't already have an image stack — one key gives access to gpt-image-1, nano-banana, flux, seedream

### Reference ads folder
Pick a folder where you'll drop screenshots of ads you like. The skill reads this folder every run and uses the images as visual references. **5-15 reference ads is the sweet spot** and dramatically improves output quality.

### Autopilot setup (optional but recommended)
The wizard asks:

> Do you want to set up autopilot mode? This adds the weekly loop that scrapes competitors, generates 10 new ads, launches a testing campaign, and promotes winners. (You can skip this and just use the manual generator.)

If yes, the wizard collects:

- **Meta ad account ID** — `act_XXXXXXXXX` from Meta Ads Manager
- **Testing campaign ID** — where new ads land each week
- **Main campaign ID** — where proven winners get duplicated
- **Daily budget for testing campaign** — total $ across all 10 test ads
- **Target CAC** — your "this is profitable" threshold
- **Kill threshold spend** — pause an ad after $X spent with zero conversions
- **Competitors to scrape** — Facebook page handles or Page IDs of 3-10 competitors

### Meta backend (auto-detected)

The wizard tries Meta Ads MCP first:
- If `mcp__meta-ads__*` tools are available, runs a test write (creates + immediately deletes a paused draft) to confirm write access works
- If the test passes, sets `meta_backend: "mcp"` — done, easiest path
- If the test fails (usually "app in development mode" error from a personal Meta token), the wizard pivots to the CLI fallback below

### Meta Ads CLI fallback

Only triggered if the MCP write test fails. The wizard walks you through:

1. Install: `uv tool install meta-ads`
2. Create a Meta Business System User token (the only token type that skips App Review for first-party use)
3. Save token + app ID + ad account ID to `~/.env` or the skill's config
4. Test: `meta whoami --json`

This step is the gnarliest 5 minutes of setup. If you're stuck, ping me.

---

## 3. Choose how the autopilot runs

After setup, the wizard asks:

> Do you want me to:
> (a) Set up a weekly routine that runs the autopilot every Monday at 9am, or
> (b) Just run it manually whenever you want fresh creatives?

### Option (a) — Weekly routine

Routines run on Claude's servers on a cron schedule. Claude Code can't create them for you — you set them up in the routines UI. The wizard prints a copy-pasteable prompt and step-by-step instructions. See `routine-template.md` for the full walkthrough.

TL;DR:
1. Open the Claude routines UI
2. New routine → paste the prompt the wizard gives you
3. Cron: `0 9 * * 1` (Monday 9am, adjust to your timezone)
4. Run once manually to test, then let it go

### Option (b) — Run manually

Skip the routine. Type `/meta-ads-autopilot` in Claude Code whenever you want a batch of fresh ads. Same pipeline runs, but it pauses for your approval before launching to Meta.

---

## 4. First test run

Either way, do **one full manual run** before trusting the routine:

```
/meta-ads-autopilot
```

This will:
- Sweep last week's testing campaign (no-op on first run)
- Pull your ad account performance
- Scrape your competitors
- Generate 10 concepts + 10 images
- Show them all to you in chat
- Ask before launching to Meta

If anything looks off — wrong competitors, wrong campaign IDs, weird image style — re-run setup and fix it before enabling the routine.

---

## 5. Where things live

```
~/.claude/skills/meta-ads-generator/
├── config.json              # your settings + creds (gitignored)
├── SKILL.md                 # main pipeline
├── autopilot.md             # weekly loop
├── promote-winners.md       # sweep logic
├── routine-template.md      # routine setup walkthrough
└── backends/                # per-backend image gen instructions

~/meta-ads-generator-references/   # your reference ad screenshots
~/meta-ads-generator-output/       # all generated creatives + logs
```

Logs from every autopilot run are kept forever in `~/meta-ads-generator-output/<brand>/autopilot-log/`. Useful when you want to know why an ad got promoted or killed.

---

## Troubleshooting

**"Higgsfield MCP not found"** — install [Higgsfield MCP](https://higgsfield.ai) in Claude Code and re-run setup.

**"Meta MCP write test failed: app in development mode"** — your Meta token doesn't have ad write scopes. Wizard will pivot to the CLI flow. See `setup.md` Meta CLI section.

**"Sweep skipped: testing_campaign_id missing"** — re-run setup and fill in your campaign IDs.

**Autopilot generated 10 great concepts but 0 images** — your image backend key is invalid or out of credits. Check `config.json` and your backend dashboard.

**Routine ran but didn't launch ads** — routines need permission to use Bash, MCP tools, and the skill folder. Check the routine's tool permissions in the UI.

---

Built by [@tenfoldmarc](https://instagram.com/tenfoldmarc). Ship questions / bugs to the GitHub issues tab.
