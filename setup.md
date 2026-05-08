# Meta Ads Generator — Setup Wizard

Run this on first use, or whenever the user wants to switch image backends. Writes `config.json` in the skill directory.

---

## Step 1 — Pick an image backend

Ask the user:

> Which image generation backend do you want to use?
>
> 1. **Higgsfield MCP** — best quality, photorealistic + typeset ads. Requires the Higgsfield MCP server installed in Claude Code. No API key needed if MCP is connected.
> 2. **kie.ai** — single API key gives you access to gpt-image-1, nano-banana, flux, seedream, and more. Best for picking models per ad. Get a key at https://kie.ai
> 3. **OpenAI direct** — uses `gpt-image-1` via your OpenAI API key. Get a key at https://platform.openai.com/api-keys
> 4. **Custom (any OpenAI-compatible API)** — bring your own endpoint + key + model. Works with Together, Fireworks, Replicate's OpenAI-compatible endpoint, self-hosted ComfyUI gateways, etc.

Wait for their answer. Default to `1` if they don't say.

---

## Step 2 — Collect credentials per backend

### If Higgsfield MCP

Verify the Higgsfield MCP tools are available (look for any tool name starting with `mcp__` that contains `generate_image`). If not present, tell the user:

> I don't see the Higgsfield MCP installed. Add it to your Claude Code MCP config first, then re-run setup. Docs: https://higgsfield.ai

If present, no key needed. Save:
```json
{ "backend": "higgsfield" }
```

### If kie.ai

Ask: "Paste your kie.ai API key." Save:
```json
{ "backend": "kie", "kie_api_key": "...", "kie_model": "gpt-image-1" }
```

Default model is `gpt-image-1`. Mention they can change `kie_model` to `nano-banana`, `flux-pro`, `seedream-3.0`, etc. by editing config.json.

### If OpenAI direct

Ask: "Paste your OpenAI API key (starts with `sk-...`)." Save:
```json
{ "backend": "openai", "openai_api_key": "...", "openai_model": "gpt-image-1" }
```

### If Custom

Ask three things in one message:
> 1. **Base URL** (e.g. `https://api.together.xyz/v1`)
> 2. **API key**
> 3. **Model name** (e.g. `black-forest-labs/FLUX.1-schnell`)

Save:
```json
{ "backend": "custom", "custom_base_url": "...", "custom_api_key": "...", "custom_model": "..." }
```

---

## Step 3 — Reference ads inbox

This is the highest-leverage step. Tell the user:

> The skill works **dramatically better** when it can see ads you actually like. Pick a folder where you'll drop reference ads (PNG / JPG screenshots of static Meta ads — yours, competitors', or anything you find inspiring). 5-15 images is the sweet spot.
>
> Default location: `~/meta-ads-generator-references/`
>
> Want to use the default, or pick a different folder?

Create the folder if it doesn't exist:
```bash
mkdir -p "<folder>"
```

Save to config:
```json
{ "reference_ads_folder": "/absolute/path/to/folder" }
```

Then tell the user:

> Folder ready at `<folder>`. Drop any ad images you love in there before running `/meta-ads-generator`. The skill will pass them to your image model as visual references so the output matches your taste.
>
> Tips:
> - Save ads from Meta Ad Library, Foreplay, Motion, or screenshots from your feed
> - Mix different brands but consistent *style energy* (the design language you want)
> - Update the folder anytime — the skill always reads what's in there at run time

---

## Step 4 — Default output folder (optional)

Ask: "Where should generated ads save? Default is `~/meta-ads-generator-output/`."

Save:
```json
{ "output_folder": "/absolute/path" }
```

---

## Step 5 — Autopilot setup (optional)

Ask:

> Want to set up **autopilot mode**? This adds a weekly loop that:
> - Sweeps last week's testing campaign (promotes winners, kills losers)
> - Pulls your ad account performance
> - Scrapes competitors' longest-running ads
> - Generates 10 new ad concepts + images
> - Launches them in your testing campaign
>
> You can skip this and just use the manual generator. Or set it up now and run it weekly via a Claude routine — or manually whenever you want a fresh batch. (y/n)

**If `n`:** skip to Step 6.

**If `y`:** collect:

1. **Meta ad account ID** — `act_XXXXXXXXX`
2. **Testing campaign ID** — where new ads launch
3. **Main campaign ID** — where promoted winners get duplicated
4. **Daily budget for testing campaign** — total $ split across 10 test ads
5. **Target CAC** — your "this is profitable" number (informational)
6. **Promote threshold CAC** — promote ads at or below this CAC (default = same as target CAC)
7. **Kill threshold spend** — pause ads after $X spent with zero conversions (default = $30)
8. **Competitors** — list of Facebook page handles or Page IDs to scrape (3-10 recommended)

### Detect Meta backend

Try MCP first. Check whether any tool name starts with `mcp__meta-ads__` (or `mcp__plugin_meta-ads__`). If found, run a write test:

> Testing Meta Ads MCP write access by creating + immediately deleting a paused draft campaign on your ad account...

Use the MCP's create-campaign tool with status=PAUSED and name like `_autopilot-write-test-<timestamp>`, then delete it.

- **Test passes** → save `meta_backend: "mcp"`. Done.
- **Test fails** with "app in development mode" or "permission" error → pivot to CLI fallback below.
- **No MCP found** → pivot to CLI fallback below.

### CLI fallback

Tell the user:

> The MCP can't write ads with your current Meta token. Let's set up the Meta Ads CLI instead — uses a Business System User token that skips Meta's app review for first-party use.

Walk them through:

1. **Install:** `uv tool install meta-ads`
2. **Verify:** `which meta` should show a path (typically `~/.local/bin/meta`)
3. **Create a System User token:**
   - Go to https://business.facebook.com → Business settings → Users → System users
   - Create a new system user, give it Admin role
   - Generate a token with scopes: `ads_management`, `ads_read`, `business_management`, `pages_read_engagement`, `pages_manage_ads`
   - Copy the token (shown once — save it)
4. **Find your App ID:** https://developers.facebook.com/apps → your app → Settings → Basic → App ID
5. **Save to `.env`** at `/Users/<you>/.env` (or wherever your project keeps env vars):
   ```
   META_ACCESS_TOKEN=<system-user-token>
   META_APP_ID=<app-id>
   META_AD_ACCOUNT_ID=act_XXXXXXXXX
   ```
6. **Test:** `meta whoami --json` — expect a successful response with your business name

Save: `meta_backend: "cli"`.

### Save autopilot block

```json
"autopilot": {
  "meta_backend": "mcp",
  "meta_ad_account_id": "act_XXXXXXXXX",
  "testing_campaign_id": "...",
  "main_campaign_id": "...",
  "daily_test_budget": 50,
  "target_cac": 25,
  "promote_threshold_cac": 25,
  "kill_threshold_spend": 30,
  "competitors": ["@brand1", "@brand2", "@brand3"]
}
```

### Routine vs manual

Ask:

> How do you want autopilot to run?
>
> (a) **Weekly routine** — runs every Monday 9am automatically (no human needed). I'll print copy-paste instructions for setting up the routine in the Claude routines UI.
> (b) **Manual only** — you'll type `/meta-ads-autopilot` whenever you want fresh creatives. The pipeline still runs end-to-end, but you approve before launch.
> (c) **Both** — set up the routine AND keep manual access (recommended).

**If (a) or (c):** open `routine-template.md` and walk the user through the routine setup step by step. Print the prompt block ready to paste, the cron string, and the UI steps.

**If (b):** tell them they can always change their mind by re-running setup or just opening `routine-template.md` when they're ready.

---

## Step 6 — Write config.json

Combine all answers into a single `config.json` in this skill's directory. Example final shape:

```json
{
  "backend": "kie",
  "kie_api_key": "...",
  "kie_model": "gpt-image-1",
  "reference_ads_folder": "/Users/yourname/meta-ads-generator-references",
  "output_folder": "/Users/yourname/meta-ads-generator-output"
}
```

Confirm with the user:

> Setup complete. Backend = `<backend>`. References at `<folder>`. You can now run `/meta-ads-generator <product-url>`.
>
> To change settings later, just say "re-run meta-ads-generator setup" or edit `config.json` directly.

---

## Notes

- API keys live in `config.json` inside the skill folder. Add this folder to `.gitignore` if you check skills into version control.
- Switching backends later is a one-command re-run — no migration needed.
- Reference ads can be added/removed at any time without re-running setup.
