# Fork manifest: features unique to this fork

Lists every change this fork (`verigen/krita-ai-diffusion`) carries on top of upstream
(`Acly/krita-ai-diffusion`). Use it before each rebase to decide, for each feature, whether to
**keep**, **drop** or **fuse** it with an upstream equivalent.

- Snapshot: 2026-11-11, branch `qt6-feature/minimax-h3-image` (HEAD `57fc4f1`)
- Base: `upstream/main` @ `828b70c` (= `v1.54.0-pre`, Qt6 / Krita 6 only)
- Next upstream target: `upstream/next` (36 commits, Generation workspace UI redesign, still 1.54.0)

Regenerate the commit list with `git log --reverse --oneline upstream/main..HEAD`.
Keep this file up to date whenever a fork feature is added, changed or dropped.

## Summary

| # | Feature | Commits | Kind | Upstream overlap (as of snapshot) |
|---|---------|---------|------|-----------------------------------|
| F1 | Prompt Library workspace + `/` inline expansion | a6bdf18, 7e0442c, 8dfe9fb | feature | none known; `next` reworks `region.py` / `diffusion.py` (conflicts) |
| F2 | LLM prompt enhancer (Ollama / OpenAI-compatible) | 97258ad | feature | none known; `next` reworks `region.py` (conflicts) |
| F3 | Qwen-Image 2.1 RGBA → RGB guards (`ensure_rgb`) | 8e27214 | fix | upstream 26aec6c handles alpha too, so re-check if this is still needed |
| F4 | Resolution multiplier limit 1.5x → 2.0x | 47257f4 | tweak | none; `next` changes `widget.py` QueuePopup |
| F5 | Custom workflow selection modifiers: pass Arch, not InpaintContext | 5b40e5a | fix | bug still present in `next`; good upstream PR candidate |
| F6 | FLUX.3 [klein] model support | 53f211f | model | **upstream PR #2641** (draft) |
| F7 | MOSS-Image model support | e2b5552 | model | **upstream PR #2640** (draft), #2643 (qt5) |
| F8 | Fibo 2.0 model support | a49d8df | model | **upstream PR #2646** (draft) |
| F9 | PiD latent upscale method (Upscale workspace) | 108415c | feature | **to be dropped on next rebase** (poor results) |
| F10 | MiniMax-H3-Image model support (T2I + edit, 16MP default / style preferred resolution, LCM + manual sigmas) | 57fc4f1 | model | none known (2026-11-11: no upstream PR or commit) |

Merge commits af755ac and 480e679 only combine the F1 and F2 feature branches and add no content.

---

## F1: Prompt Library workspace + inline `/` expansion

**Commits:** a6bdf18 (feature, squashed from `feature/qwen_image_21` and ported from Qt5 to Qt6),
7e0442c (fix: the completion inserted the top-ranked entry instead of the selected one, so the entry
is now captured from `activated(QModelIndex)`), 8dfe9fb (the `/` trigger character is removed on insert).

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

**Rebase risk:** high. `upstream/next` rewrites `ui/region.py` (edit mode now has a separate prompt and
no regions of its own) and adds to `ui/diffusion.py`. A trial merge conflicts in both files. The
save action and the `/` completer have to be re-attached to the new prompt widgets, including the
edit-mode prompt.

**Default decision:** keep.

## F2: LLM-backed prompt enhancer

**Commit:** 97258ad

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

**Rebase risk:** medium-high. Same `ui/region.py` hotspot as F1. `ui/settings_widgets.py` also changed
upstream (Krita slider+spin widgets).

**Default decision:** keep.

## F3: Qwen-Image 2.1 RGBA → RGB guards

**Commit:** 8e27214 (authored 2026-09-28, before upstream merged Qwen 2.1)

**What it does:** adds `ComfyWorkflow.ensure_rgb()`, which composites onto an opaque background to drop
alpha. It is applied before `VAEEncode`, `ImageUpscaleWithModel` and `INPAINT_ColorMatch` in `scale`,
`scale_refine_and_decode`, `inpaint`, `refine` and `refine_region` for archs with `supports_alpha`.
It fixes the "expected 3 channels, got 4" crashes.

**Note:** the commit message mentions bumping the tooling-nodes and inpaint-nodes pins, but the diff
only touches `backend/comfy_workflow.py` and `backend/workflow.py`. The pins came from upstream
(5116677).

**Rebase risk:** medium. Upstream 26aec6c ("Make transparency/alpha for Qwen 2.1 work properly") covers
the same ground. Before each rebase, test Qwen 2.1 inpaint, refine and upscale without F3. If
upstream already handles it, **drop F3**. Otherwise keep it and consider sending it upstream.

**Default decision:** re-verify, then likely fuse or drop.

## F4: Resolution multiplier limit 2.0x

**Commit:** 47257f4. `ui/settings.py` (`SliderSetting` range 0.3–2.0) and `ui/widget.py`
(QueuePopup slider `setRange(3, 20)`).

**Rebase risk:** low, but `next` edits `ui/widget.py`. If upstream replaces the QSlider with Krita's
slider+spin widget, re-apply the new maximum to the new widget.

**Default decision:** keep (two-line re-apply).

## F5: Custom workflow selection modifiers fix

**Commit:** 5b40e5a. In `model/model.py` (custom workflow path, `ETN_KritaSelection`),
`get_selection_modifiers` was passed an `InpaintContext` where an `Arch` was expected. The fix passes
`ctx` only for `InpaintContext.mask_bounds` and `self.arch` otherwise.

**Rebase risk:** low, though `next` changes about 300 lines in `model/model.py`. The bug is still present
in `upstream/next` (`get_selection_modifiers(ctx, ...)`).

**Default decision:** keep. Good candidate for an upstream PR; once merged upstream, drop it.

## F6 / F7 / F8 / F10: New model architectures

All four follow the same pattern and build on each other in this order: F6, then F7, then F8, then F10. Each
one rewrites the same lines and bumps `comfy_version`.

| | F6 FLUX.3 [klein] (53f211f) | F7 MOSS-Image (e2b5552) | F8 Fibo 2.0 (a49d8df) | F10 MiniMax-H3-Image (57fc4f1) |
|-|-|-|-|-|
| `Arch` | `flux3` ("Flux 3 Klein"), `is_flux3` | `moss` ("MOSS Image") | `fibo2` ("Fibo 2") | `minimax_h3` ("MiniMax H3 Image") |
| Text encoder | `qwen_3vl_4b` | `qwen_35_9b` (new resource id + filename aliases) | `qwen_3vl_4b` | `qwen_3vl_32b_minimax` (new resource id + aliases), CLIP type `minimax` |
| VAE | `flux2` | `flux2-vae_small` / `flux2` | `flux2` | `minimax_h3_image_vae` |
| Edit-capable | yes (`edit-flux3.json`) | no | yes (`edit-fibo2.json`) | yes, same checkpoint (`supports_edit`, no edit style) |
| Styles | `flux3-klein.json` | `moss-image.json` | `fibo2.json` | `minimax-h3-image.json` (int8_convrot and w4a8 quants) |
| comfy_version | → 45bf90d | → eb460bb | → 87ed5a0 | → 989d93d (v0.45.0) |

**Files touched by each:** `backend/api.py`, `backend/comfy_workflow.py` (loader/encode nodes),
`backend/resources.py` (Arch enum, resource ids, required models, `comfy_version`),
`backend/workflow.py`, `presets/samplers.json`, `icons/sd-version-*-{dark,light}.svg`,
`ui/theme.py`, `tests/test_resources.py`. F6 also touches `ui/style.py`. F7 also touches
`backend/comfy_client.py`. F10 also touches `backend/comfy_client.py` (text encoder list),
`backend/resolution.py`, `tests/test_resolution.py` and `tests/test_workflow.py`.

**F10 specifics (must survive any rebase or upstream fusion):**
- **16MP rule.** MiniMax-H3-Image is native between 4 and 20MP and gives the best results at 16MP.
  `resolution.prepare_diffusion_input` returns early via `_prepare_minimax_h3`: initial = desired is
  the canvas scaled to `minimax_h3_pixel_count(style)`, as a multiple of 32 (`diffusion_multiple`).
  That is 16MP (`minimax_h3_pixels`) by default; a style's Preferred Resolution (side length,
  squared, e.g. 6928 = 48MP) overrides it, so 4/8/16/24/32/48MP variants are separate styles.
  The style editor allows up to 10000 and its Override checkbox starts MiniMax at 4000 (16MP).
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
  (`Style.get_steps`). Strength below 1 starts at the fixed sigma closest to the strength
  (`workflow.sigma_start_step`, at least one step) via `SplitSigmas`. The strength widget shows and
  snaps to that cut. The old "MiniMax H3 - Euler" preset stays for existing user styles.
- The in-graph prompt expander from the reference workflows (TextGenerateV2 + Qwen3.5-9B) was left
  out on purpose. Use F2 instead.
- **Tooling dependency:** `verigen/comfyui-tooling-nodes` branch `feature/minimax-h3-image` (8ea598d)
  maps `MiniMaxH3Image` → `minimax-h3-image`. It also has a key-based fallback (`detect_minimax_h3_image`)
  so the quantized DiTs (int8_convrot, w4a8) are detected. Without it the checkpoint shows as unknown.

**Shared hotspots** (these conflict with any upstream model addition): the `Arch` enum and `from_string`,
`Arch.is_edit`-style predicates (`... or self.is_flux3 or self in (Arch.qwen2, Arch.fibo2)`),
`case Arch.krea2 | Arch.flux3 | Arch.fibo2:` match arms, the `arch.is_flux2 or ...` checks in
`resources.py`, the `Arch.list()` entries, and `comfy_version`.

**Rebase risk:** high once the upstream PRs land. Draft PRs #2641 (Flux 3 Klein), #2640 (MOSS) and
#2646 (Fibo 2.0) implement the same models.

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

## F9: PiD latent upscale method

**Commit:** 108415c (latest)

**What it does:** adds a "PiD (latent upscale)" entry to the Upscale workspace model list. The canvas
is VAE-encoded with the style's VAE and optionally refined at a configurable scale (default 1.5x,
capped by max pixels). The latent is then upscaled by the custom node `VerigenPiDTiledUpscale`
(Verigen custom node), decoded with the pixel_space VAE and resized to the target size, all in one
job. The PiD model is chosen by VAE latent family (currently `qwenimage`: Krea 2, Qwen, Anima). With
refine off, no diffusion model is loaded. The method is fail-safe: if the node, the PiD model or the
`gemma_2_2b` encoder is missing, the entry is disabled and the tooltip gives the reason.

**Files:**
- `backend/api.py`: `UpscaleInput.refine`, `refine_scale`, `pid_tile_size`
- `backend/workflow.py`: `pid_tile_count`, `pid_upscale_and_decode`, `pid_upscale_extent`, `upscale_pid`
- `backend/comfy_workflow.py`: PiD node wrappers
- `backend/resources.py`: PiD model and encoder resources
- `backend/client.py`, `backend/comfy_client.py`: detecting the PiD node and models
- `model/model.py`: job dispatch for the PiD method
- `ui/upscale.py`: model list item, refine controls, availability tooltip
- `tests/test_resources.py`, `tests/test_workflow.py`

**External dependency:** the Verigen PiD custom node pack must be installed on the ComfyUI server.
It is not part of upstream's managed install.

**Rebase risk:** medium. A trial merge with `next` conflicts in `ui/upscale.py`. Upstream renamed
`model.style` / `style_changed` to `model.active_style` / `active_style_changed`, and F9 uses the old
names (`self.style`, `model.style_changed.connect(self._update_pid_item)`), so they must be renamed
during the rebase. Upstream PR #2619 (RTX VSR upscale) also adds an upscale method in the same widget
and model list. If it lands, combine both methods in one list.

**Decision: DROP on the next rebase, before any other feature.** The results were disappointing
(decided 2026-11-10). Drop all of commit 108415c: the `UpscaleInput` fields (`refine`,
`refine_scale`, `pid_tile_size`), the `pid_*` workflow functions, the node wrappers, the resources,
the client detection, the model dispatch and the UI item, plus its tests. Afterwards, grep for `pid`
to confirm nothing is left. Commits made later that build on F9 (if any) need to be checked as well.

---

## Rebase checklist

1. `git fetch upstream` and update the snapshot header (base commit, target branch).
2. For each feature row, re-check upstream for overlap: open/merged PRs, `git log upstream/<target>`,
   grep for the feature's key identifiers (`Arch.flux3`, `Arch.minimax_h3`, `ensure_rgb`, `get_selection_modifiers(ctx`,
   `PromptLibrary`, `llm_client`, `pid_`).
3. Record a decision per feature (keep / drop / fuse) in the table below before rewriting history.
   For overlapping models (F6–F8, F10), follow the equivalence policy. Anything that isn't proven
   equivalent has to be discussed with the user before rebasing.
4. Drop F9 first. Then rebase in the order F3 → F5 → F4 → F6 → F7 → F8 → F10 → F1 → F2 (fixes first,
   then models, then UI features), dropping features as decided.
5. Run `ruff check`, `ruff format`, `pyright`, `pytest tests --ci` and `python scripts/design.py --exit`.
   If F3, F6–F9 or workflows were touched, also run `pytest tests/test_workflow.py`.
6. Update this manifest: new commit hashes, removed features, new overlaps.

## Decision log

| Date | Upstream target | Feature | Decision | Notes |
|------|-----------------|---------|----------|-------|
| 2026-11-10 | next rebase | F9 PiD upscale | drop (first) | results disappointing |
| 2026-11-10 | standing policy | F6–F8 models | prefer upstream only if proven equivalent | otherwise discuss with the user first |
| 2026-11-11 | standing policy | F10 MiniMax-H3-Image | keep; same equivalence policy as F6–F8 | the 16MP rule and the no-16MP-over-network rule are required in any fused version |
