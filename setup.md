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

## Step 5 — Write config.json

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
