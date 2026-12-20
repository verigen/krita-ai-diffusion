# Fork manifest: features unique to this fork

Lists every change this fork (`verigen/krita-ai-diffusion`) carries on top of upstream
(`Acly/krita-ai-diffusion`). Use it before each rebase to decide, for each feature, whether to
**keep**, **drop** or **fuse** it with an upstream equivalent.

- Branch: `verigen-features`, linear, one squashed commit per feature. Not planned for upstream PRs.
- Base: upstream release `v2.0.1` (`2619811`), same as the fork's `main`. Snapshot: 2026-12-20
- Fixes are squashed into the commit of the feature they fix.
- The newest feature in active development stays the last commit, so it can simply be amended.
- Commits are referred to by title, because hashes change with every squash.

List the commits with `git log --reverse --oneline main..verigen-features`.
Keep this file up to date whenever a fork feature is added, changed or dropped.

## Features, in commit order

| # | Feature | Commit title | Status against upstream 2.0.1 |
|---|---------|--------------|-------------------------------|
| F4 | Resolution multiplier limit 1.5x → 2.0x | Increase resolution multiplier limit to 2.0x | upstream limit is 1.5x |
| F6 | FLUX.3 [klein] | Add FLUX.3 [klein] model support | not in upstream (PR #2641 closed unmerged) |
| F7 | MOSS-Image extras | Extend MOSS-Image model support | model is in upstream (d94cdda), extras are not |
| F8 | Fibo 2.0 | Add Fibo 2.0 model support | not in upstream (PR #2646 closed unmerged) |
| F1 | Prompt Library workspace + `/` expansion | Add Prompt Library workspace with inline expansion | not in upstream |
| F2 | LLM prompt enhancer | Add LLM-backed prompt enhancer | not in upstream |
| F10 | MiniMax-H3-Image (T2I + edit, 16MP default / style preferred resolution, LCM + fixed sigmas) | Add MiniMax-H3-Image model support | not in upstream |

Dropped:
- **F3** Qwen 2.1 RGBA → RGB guards: no longer needed. The ComfyUI and inpaint-nodes versions pinned by
  2.0.1 handle RGBA in VAE encode, `ImageUpscaleWithModel` and `INPAINT_ColorMatch` and keep the alpha
  channel, which F3 flattened.
- **F5** Custom workflow selection modifiers: fixed upstream in 10fc04a.
- **F9** PiD latent upscale: poor results. Last contained in `108415c`.

## F1: Prompt Library workspace + inline `/` expansion

**What it does:** a searchable, persistent library of saved positive prompts in a new dock workspace.
You can filter by name, body, tags, category and favorites. Prompts can be saved from the region
editor or the library page and applied back into the active prompt. Typing `/` in a positive prompt
box opens a popup of library entries and expands the typed `/token` in place, using the existing
autocomplete engine.

**Files:**
- new: `ai_diffusion/prompt_library.py` (storage/model), `ai_diffusion/ui/prompt_library.py`,
  `icons/workspace-prompts-{dark,light}.svg`, `tests/test_prompt_library.py`,
  `docs/agent/PROMPT_LIBRARY_PLAN.md`, `docs/agent/PROMPT_EXPANSION_PLAN.md`
- hooks into upstream files: `extension.py` (workspace registration), `model/root.py`, `model/model.py`
  (workspace enum), `ui/diffusion.py`, `ui/region.py` (save-to-library action in prompt widget),
  `ui/widget.py`, `ui/autocomplete.py` (`/` completer)

**In 2.x:** the prompt header (icon, label, buttons) is always visible, upstream only shows it when the
document has regions. Without this the save and enhance buttons would be hidden. `region.positive`
resolves to the generate or the edit prompt, so the buttons and `/` work for both.

**Rebase hotspots:** `ui/region.py`, `ui/diffusion.py`, `model/root.py`.

## F2: LLM-backed prompt enhancer

**What it does:** rewrites text prompts with an Ollama or OpenAI-compatible LLM before generation.
It has its own "Prompt Enhancer" settings tab (backend, URL, API key, model, timeout, VRAM handling,
e.g. unloading ComfyUI models before calling the LLM).

**Files:**
- new: `backend/llm_client.py`, `model/prompt_enhancer.py`, `prompt_enhancer.py`, `ui/prompt_enhancer.py`,
  `tests/test_llm_client.py`, `tests/test_prompt_enhancer.py`, `tests/mock/http.py`,
  `docs/agent/PROMPT_ENHANCER_PLAN.md`, `docs/agent/problem.png`
- hooks into upstream files: `backend/client.py` + `backend/comfy_client.py` (free-VRAM hook), `model/root.py`,
  `settings.py` (new settings keys), `ui/settings.py` (new tab), `ui/settings_widgets.py`,
  `ui/region.py` (enhance button in prompt widget)

**Rebase hotspots:** `ui/region.py`, `ui/settings_widgets.py`, `model/root.py`.

## F4: Resolution multiplier limit 2.0x

`ui/settings.py` (`SliderSetting` range) and `ui/widget.py` (`AdvancedSettingsWidget.resolution_input`).

## Model architectures

| | F6 FLUX.3 [klein] | F7 MOSS-Image | F8 Fibo 2.0 |
|-|-|-|-|
| `Arch` | `flux3`, `is_flux3` | `moss` (upstream) | `fibo2` |
| Text encoder | `qwen_3vl_4b` | `qwen_35_9b` (upstream) | `qwen_3vl_4b` |
| VAE | `flux2` | `flux2-vae_small` / `flux2` | `flux2` |
| Edit-capable | yes (`edit-flux3.json`) | no | yes (`edit-fibo2.json`) |
| Style | `flux3-klein.json` | `moss.json` (upstream) | `fibo2.json` |

**F6** also maps Civitai's FLUX.3 base model name to `Arch.flux3` (`files.civitai_arch`).

**F7 extras on top of upstream:** skip-layer guidance on layer 22 (`SkipLayerGuidanceDiTSimple`, end
0.5), `EmptyFlux2LatentImage`, base cost 6, the `flux2-vae_small`, `qwen_3.5_9b` and `qwen_35_9b` file
name patterns, the base checkpoint, and the "MOSS - Euler" preset. The fork's former `moss-image.json`
style is replaced by upstream's `moss.json`. Its `rescale_cfg` 0.7 was not carried over: it only
applies to zero-SNR models and never had an effect.

**Server pins:** `comfy_version` is upstream's (`237920d`), which is newer than any kept model needs.

**Tooling nodes:** detection of Fibo 2 needs the `verigen-features` branch of the
comfyui-tooling-nodes fork, which follows the same one-commit-per-feature rule. Upstream's tooling
nodes already detect MOSS and FLUX.3.

### F10: MiniMax-H3-Image

`Arch.minimax_h3`, text encoder `qwen_3vl_32b_minimax` (CLIP type `minimax`), VAE `minimax_h3_image_vae`,
style `minimax-h3-image.json` (int8_convrot and w4a8 quants). The same checkpoint generates and edits.
Also touches `backend/resolution.py`, `style.py`, `ui/style.py` and `ui/widget.py`.

**F10 specifics (must survive any rebase or upstream fusion):**
- **16MP rule.** MiniMax-H3-Image is native between 4 and 20MP and gives the best results at 16MP.
  `resolution.prepare_diffusion_input` returns early via `_prepare_minimax_h3`: initial = desired is
  the canvas scaled to `minimax_h3_pixel_count(style)`, as a multiple of 32 (`diffusion_multiple`).
  That is 16MP (`minimax_h3_pixels`) by default; a style's Preferred Resolution (side length,
  squared, e.g. 6928 = 48MP) overrides it, so 4/8/16/24/32/48MP variants are separate styles.
  The style editor allows up to 10000 (upstream: 8192) and its Override checkbox starts MiniMax at 4000 (16MP).
  It ignores the resolution multiplier, max pixel count and batch size settings, and it applies to
  generate, refine/edit, inpaint crops and Live.
- **No 16MP image over the network.** The client never upscales. Images and masks are uploaded at
  canvas or crop size, and scaled to 16MP in the graph (`scale_to_initial`). Results are scaled back
  to the target in the graph (`scale_to_target`) before `ETN_SaveImageCache`. Canvases above 16MP are
  downscaled before upload and upscaled back with the fast upscaler.
- **5D latent.** The model needs a `[B,24,1,H/16,W/16]` latent. `generate()` uses the empty latent
  returned by `MiniMaxH3ImageConditioning` (`encode_prompt(..., extent=)`) instead of
  `empty_latent_image`. Refine/inpaint VAE-encode (the VAE has `latent_dim = 3`), and
  `SetLatentNoiseMask` works on 5D latents.
- `text_encode_minimax_h3` always passes an explicit width/height (an extent, or `GetImageSize` of the
  input). With 0 the node falls back to a 1024–2048 short edge. The negative prompt is
  `ConditioningZeroOut` (cfg 1, so `BasicGuider`).
- **Sampler preset "MiniMax H3 - LCM"** (from the tuned reference workflows): `SamplerLCM`
  (`s_noise` 1.1 → `s_noise_end` 0.9, `noise_clip_std` 0) over the fixed `ManualSigmas`
  `1, 0.9675, 0.8875, 0.75, 0.5328, 0.232, 0`. For this, `SamplerPreset` and `SamplingInput` gained
  optional `sigmas` and `sampler_args`. With sigmas set, the step count is always `len(sigmas) - 1`
  (`Style.get_steps`); upstream's `fixed_step_count` is also set, which disables the steps slider. Strength below 1 starts at the fixed sigma closest to the strength
  (`workflow.sigma_start_step`, at least one step) via `SplitSigmas`. The strength widget shows and
  snaps to that cut. The old "MiniMax H3 - Euler" preset stays for existing user styles.
- The in-graph prompt expander from the reference workflows (TextGenerateV2 + Qwen3.5-9B) was left
  out on purpose. Use F2 instead.
- **Tooling dependency:** `verigen/comfyui-tooling-nodes` branch `verigen-features`
  maps `MiniMaxH3Image` → `minimax-h3-image`. It also has a key-based fallback (`detect_minimax_h3_image`)
  so the quantized DiTs (int8_convrot, w4a8) are detected. Without it the checkpoint shows as unknown.

**Shared hotspots** (conflict with any upstream model addition): the `Arch` enum, `from_string`,
`supports_edit`, `text_encoders`, `Arch.list()`, `can_substitute_instruction`, `search_paths` and
`required_resource_ids` in `resources.py`; `load_checkpoint_with_lora`, `encode_prompt` and
`_layer_replace` in `workflow.py`; `presets/samplers.json`.

**Policy, per model:**
- upstream has not merged it → **keep**, rebased onto upstream's current `Arch` list.
- upstream merged the model → prefer upstream's version and drop the fork commit, **but only after
  proving the two are equivalent**. Compare them point by point:
  - supported modes: txt2img, img2img/refine, inpaint, edit, regions, control layers, alpha
  - text encoder and VAE resource ids, plus the filename aliases (e.g. the fork's `qwen_35_9b` alias list)
  - workflow nodes and parameters: loader, encode, sampling, schedule, CFG/shift
  - style presets (normal and edit), sampler presets, icons
  - the arch string stored in users' saved styles (`flux3`, `moss-image`, `fibo2`)
  - the required `comfy_version` and custom-node pins
- If everything matches or upstream is a strict superset, drop the fork commit. If anything is
  different or missing upstream, or equivalence can't be shown, **stop and discuss with the user
  before rebasing**. Present the differences and suggest which fork improvements to keep (fused on
  top of upstream's version) and which to drop.
- Never silently drop the fork version, and never keep both side by side.
- `comfy_version`: always take the newer of upstream's and the fork's pins. Never drop a pin a kept
  model needs.

## Rebase checklist

1. `git fetch upstream`, fast-forward `main` to the new release, update the header above.
2. For each feature, re-check upstream for overlap: PRs, `git log`, and grep for its identifiers
   (`Arch.flux3`, `Arch.fibo2`, `Arch.minimax_h3`, `PromptLibrary`, `llm_client`).
3. Record a decision per feature (keep / drop / fuse) in the log below. For models follow the policy.
4. Rebase `verigen-features` onto `main` in a separate worktree. Krita loads the plugin from the main
   checkout, so don't leave that one half-migrated.
5. Run `ruff check`, `ruff format`, `ty check`, `pytest tests --ci` and
   `python scripts/design.py --fake-client --exit`. After workflow changes also run
   `pytest tests/test_workflow.py` (needs a server).
6. Update this manifest.

## Decision log

| Date | Upstream target | Feature | Decision | Notes |
|------|-----------------|---------|----------|-------|
| 2026-11-10 | next rebase | F9 PiD upscale | drop (first) | results disappointing |
| 2026-11-10 | standing policy | F6–F8 models | prefer upstream only if proven equivalent | otherwise discuss with the user first |
| 2026-11-11 | standing policy | F10 MiniMax-H3-Image | keep; same equivalence policy as F6–F8 | the 16MP rule and the no-16MP-over-network rule are required in any fused version |
| 2026-12-20 | history cleanup | F9 PiD upscale | dropped | one commit per feature on `qt6-features-clean` |
| 2026-12-20 | v2.0.1 | F3, F5 | dropped | covered by upstream, see above |
| 2026-12-20 | v2.0.1 | F7 MOSS-Image | fuse | upstream version plus the fork's extras |
| 2026-12-20 | standing policy | all | single `verigen-features` branch | one squashed commit per feature, MiniMax-H3 last |
