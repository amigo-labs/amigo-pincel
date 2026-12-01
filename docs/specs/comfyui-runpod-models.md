---
status: todo
created: 2026-12-01
size: L
mode: shell
design: [pincel.md §15 (2026-11-06 Managed ComfyUI install), pincel.md §15 (2026-12-01 RunPod Serverless)]
depends_on: [comfyui-runpod, comfyui-install]
---

# Stronger models and RunPod model downloads

## Context

`comfyui-runpod` gives Pincel a RunPod setup: a generation endpoint, a downloader endpoint and a network volume with the models. This spec lets the user put catalog models onto that volume and take them off again, through jobs on the downloader endpoint (as in the owner's project `daniel-rck/h3nry`).

The catalog of `comfyui-install` gains stronger models (owner 2026-12-01): two SDXL fine-tunes, Flux.1 dev, SD 3.5 Large and Qwen-Image; Flux.1 schnell is already in it. A pixel-art LoRA for Flux.1 dev and one for Qwen-Image join the existing Pixel Art XL for SDXL, so Pixel mode (`comfyui-generate-pixel`) can use the stronger models too. Every catalog entry, for the local install and for RunPod alike, shows what the model is good at (owner 2026-12-01). Some sources need a Hugging Face login; Pincel keeps the user's Hugging Face token in the system keychain; the local install downloads gated packages with it, and for RunPod it is sent only with the download job that needs it. Qwen-Image consists of separate files (diffusion model, text encoder, VAE), so the built-in workflows gain a variant for such models.

## Terms

| Term | Meaning |
| ---- | ------- |
| Catalog | The pinned model packages of `comfyui-install`, shared by the local install and RunPod |
| Package | One catalog entry: one or more files, each pinned by URL, size and SHA-256 |
| Strengths | One to three short labels per package naming what it does well, e.g. "Photorealism", "Text in images", "Fast" |
| Gated package | A package whose pinned source requires a Hugging Face account that accepted the model's license; marked when the package is pinned |
| Change | One run of adding and removing packages on the volume, started by the user's confirmation |
| Verified file | A file on the volume whose SHA-256 matched its pin when it was downloaded; the downloader records that next to the file |
| Model list | As in `comfyui-runpod`: the models on the volume as the downloader endpoint last reported them |

## Scope

### In scope

- New catalog packages: Juggernaut XL, RealVisXL (SDXL fine-tunes), Flux.1 dev (fp8, one file), SD 3.5 Large (fp8, one file), Qwen-Image (fp8, separate files)
- Strengths, size, license and minimum VRAM / memory for every catalog package, in the local install wizard and the RunPod model list
- Pixel-art LoRAs for Flux.1 dev and for Qwen-Image, offered only with their base model
- Model families SD 3.5 and Qwen-Image for the Generate panel (generation size, negative prompt)
- A built-in workflow variant for models made of separate files, with ComfyUI core nodes only
- A Hugging Face token in the system keychain for gated packages
- Adding and removing packages on the RunPod volume through the downloader endpoint, with progress, resume and SHA-256 checks
- English and German strings

### Out of scope

- Instruction-based editing models (Flux.1 Kontext, Qwen-Image-Edit) — because they need their own working mode in the panel; backlog
- FLUX.2 dev, HiDream, Chroma — because the owner chose Qwen-Image as the only additional model besides the four named (2026-12-01)
- Models by arbitrary URL (Civitai, Hugging Face links as in h3nry's LoRA manager) — because every package is pinned by URL and SHA-256 (Decision Log 2026-11-06); a later spec can add it
- Further LoRAs beyond the two pixel-art LoRAs — because the owner chose those two (2026-12-01)
- LoRAs from Civitai by link — because the owner keeps the fixed catalog with pinned SHA-256 (2026-12-01); a Civitai file joins only if its URL can be pinned and downloads without a login
- Uploading models from the user's computer — because the downloader fetches from the source directly, which is faster than an upload from a home connection

## Acceptance criteria

- [ ] AC-01 (always): The catalog lists, besides the packages of `comfyui-install` AC-04, Juggernaut XL, RealVisXL, Flux.1 dev, SD 3.5 Large and Qwen-Image, each with its strengths, download size, license and minimum VRAM / memory.
- [ ] AC-02 (always): The local install wizard and the RunPod model list show the same packages with their strengths; in the RunPod list the minimum VRAM is compared with the memory that names the generation endpoint's GPU tier (24, 48 or 80 GB) instead of the local hardware, and highlighted when the tier has less.
- [ ] AC-03 (state): While no Hugging Face token is stored, a gated package shows "Needs a Hugging Face account" with a token field and a link to the model's license page, and it cannot be selected.
- [ ] AC-04 (event): When the user enters a Hugging Face token, then the editor checks it against Hugging Face and either stores it in the system keychain or shows "Token rejected" or "Hugging Face not reachable"; "Remove token" deletes it; without a usable keychain the token field shows the message of `comfyui-runpod` AC-03.
- [ ] AC-05 (event): When the user selects RunPod packages to add or remove and confirms, then the license of each package to add not accepted before must be accepted (as in `comfyui-install` AC-05; an acceptance counts for the local install and RunPod alike), and the editor starts one change on the downloader endpoint. As locally, selecting the pixel-art LoRA selects SDXL base; unlike locally, the volume may end up without any checkpoint, because a RunPod setup starts with an empty volume.
- [ ] AC-06 (state): While a change runs, the dialog shows the package being downloaded, its bytes downloaded and total, and the number of packages done and left, and offers Cancel.
- [ ] AC-07 (event): When a change finishes, then every added file on the volume is verified, every removed package's files are gone (a file already missing counts as removed; one that cannot be deleted is reported as "Could not remove <file>"), and the model list shows every package on the volume as installed.
- [ ] AC-08 (error): If a downloaded file does not match its pinned SHA-256, then it is deleted from the volume and the change reports "Download corrupted: <file>"; the other packages of the change continue.
- [ ] AC-09 (error): If a gated download is refused because the account has not accepted the model's license, or the token is no longer valid, then that package stops with "Accept the license of <model> on huggingface.co first" (with the link) or "Hugging Face token rejected"; the other packages continue.
- [ ] AC-10 (error): If a change stops before it finishes (cancelled, the source unreachable, the downloader's time limit reached, RunPod refusing the job), then the dialog shows the reason and Retry; a retry keeps verified files and continues partly downloaded files where the source allows it.
- [ ] AC-11 (state): While the selected additions do not fit into the volume's free space (as the downloader last reported it, plus what the selected removals free; a change removes before it downloads), "Apply changes" is disabled and the dialog shows the space needed and free.
- [ ] AC-12 (error): If a change starts while another runs on the volume (from this or another computer), then it ends at once with "Models are being changed — try again when it is done" and changes nothing; packages being added are not offered for generation until they are verified, and a package being removed is no longer offered.
- [ ] AC-13 (state): While a RunPod generation of this app is queued or running, removing packages is disabled.
- [ ] AC-14 (event): When the model list is refreshed (`comfyui-runpod` AC-11), then files that are not verified, or verified against a SHA-256 this Pincel version no longer pins, are shown as "Unverified" or "Outdated" with "Download again" and stay usable for generation; files that match no package are listed by file name and offered as checkpoints or LoRAs by their folder.
- [ ] AC-15 (event): When the user generates with a model made of separate files (Qwen-Image), then text to image, image to image and inpainting behave as `comfyui-generate` AC-05 – AC-07 require for a single-file model; the workflow uses ComfyUI core nodes only.
- [ ] AC-16 (always): The model families SD 3.5 and Qwen-Image have a native size for the generation size of `comfyui-generate` (SD 3.5: 1024², Qwen-Image: 1328²), and the negative prompt stays enabled for both.
- [ ] AC-17 (error): If only some files of a separate-file package are on the server or the volume, then the model is not offered for generation, and the server dialog (local or RunPod) names the missing files.
- [ ] AC-18 (always): Strengths, the token field, the change's states and all errors are translated in English and German; model names are not translated.
- [ ] AC-21 (always): The catalog lists a pixel-art LoRA for Flux.1 dev and one for Qwen-Image with strengths "Pixel art"; selecting either for installation selects its base model, deselecting the base model deselects it, and the Generate panel offers each only while its base model is the chosen model.
- [ ] AC-22 (event): When the user generates with Qwen-Image and its pixel-art LoRA, then the LoRA applies with the chosen LoRA strength as it does for single-file models (`comfyui-generate` AC-03).
- [ ] AC-20 (event): When the app is ended while a change runs, then the change goes on on RunPod, and the next time the dialog opens it shows that change's progress or result.
- [ ] AC-19 (state, manual: needs a RunPod account and a Hugging Face account): Adding Flux.1 dev and Qwen-Image to an empty volume ends with both in the model list as verified; on the 48 GB tier, "a sign that says PINCEL" with Qwen-Image shows the word PINCEL legibly in at least one of four variants.

## Technical notes

- **Catalog entries.** Pinned like `comfyui-install` (license name and URL, minimum VRAM / memory), plus `strengths` (message keys), `gated` and a list of files, each with URL, size, SHA-256 and model folder (`checkpoints`, `diffusion_models`, `text_encoders`, `vae`, `loras`, `upscale_models` — the last for Real-ESRGAN from `ai-upscale`). Strengths: SD 1.5 "Fast", "Low VRAM"; SDXL base "Versatile"; Flux.1 schnell "Fast", "Prompt following"; Juggernaut XL "Photorealism", "People"; RealVisXL "Photorealism", "Portraits"; Flux.1 dev "Detail", "Prompt following"; SD 3.5 Large "Composition", "Styles"; Qwen-Image "Text in images", "Prompt following"; each pixel-art LoRA "Pixel art".
- **Downloader jobs** (added to `comfyui-runpod`'s downloader image, after h3nry's `downloader/handler.py`): `{"download": [{file, folder, url, sha256}], "remove": [{file, folder}], "hf_token"}` — removals first, then downloads; `wget -c` into `<file>.part`, SHA-256 check, rename, a `<file>.sha256` marker; progress through `progress_update`; an exclusive lock file on the volume (`flock`) makes AC-12 hold across computers. The token travels only in the job input and is never written to the volume or the log. Execution timeout 7200 s.
- **Separate-file workflow.** The model's diffusion model, text encoder and VAE loaders (`UNETLoader`, `CLIPLoader`, `VAELoader`) and the sampling nodes of ComfyUI's own example workflow for the model, all core nodes, in place of `CheckpointLoaderSimple`; a LoRA on such a model goes through `LoraLoaderModelOnly`.
- **Tests.** Rust tests against a mock RunPod API and a mock downloader; the downloader's handler tested in the CI job that builds its image; the catalog table checked like `comfyui-install`'s; Playwright against the mocked Tauri bridge; AC-19 manual.

## Edge cases

| Scenario | Expected behavior |
| -------- | ----------------- |
| Token valid, license accepted for Flux.1 dev only | Flux.1 dev downloads; SD 3.5 Large stops as in AC-09 |
| A pinned URL is gone | "Download no longer available — update Pincel" (as `comfyui-install` AC-08), the other packages continue |
| The volume fills up during a download (another computer added files) | The package stops with "RunPod volume full", its partial file is deleted, verified files stay |
| The same package is installed locally and on RunPod | Both lists show it; each is managed separately |
| Selecting the pixel-art LoRA for RunPod | Selects SDXL base too (AC-05) |
| Another computer removes a package this computer has a job queued for | The job fails with `comfyui-runpod` AC-21's "<model> is not on the RunPod volume — refresh the models" |
| One file of a separate-file package fails its check, the others pass | That file is deleted (AC-08); the package is incomplete and not offered (AC-17) until a retry completes it |
| Removing every checkpoint from the volume | Allowed (the volume starts empty); the status then shows "No model installed" (`comfyui-runpod` AC-10) |
| The downloader worker cannot start (no worker free in the data center) | The change waits as a queued job and shows "Waiting for the downloader…"; Cancel ends it |

## Assumptions

| Assumption | Reason | Risk |
| ---------- | ------ | ---- |
| Juggernaut XL and RealVisXL as the SDXL fine-tunes | Widely used photorealistic SDXL fine-tunes that run where SDXL runs | Their licenses and whether their source needs a login are checked when pinning; one that needs a login is marked gated, one whose license forbids use through Pincel's catalog is replaced |
| The two pixel-art LoRAs are chosen when pinning | Several exist for each base model; the pick needs a license that allows use through Pincel, a source on Hugging Face (or a pinnable Civitai URL) without login, and a test render | If none qualifies for a base model, that LoRA is left out and the spec revised |
| SD 3.5 Large's native size is 1024² | Stability AI trained and documents it at one megapixel | none known |
| Flux.1 dev and SD 3.5 Large as single fp8 files (Comfy-Org builds with text encoders included) | They load with `CheckpointLoaderSimple` like the existing packages and fit 24 GB | Slightly lower quality than full precision; if no such build is pinnable, they become separate-file packages |
| Qwen-Image needs 24 GB at least, 48 GB recommended | The fp8 diffusion model is about 20 GB; ComfyUI moves the text encoder out of GPU memory after encoding | It may run out of memory on 24 GB; the AC-19 check uses 48 GB |
| Qwen-Image's native size is 1328² | Its reference workflow generates at that size | A different pinned build may prefer another size; the table moves with the pin |
| The downloader's 2-hour limit | Large packages are 10–20 GB; at RunPod data center speeds that takes minutes, and h3nry's 71 GB set fits in 2 h | A very slow source needs a retry, which continues the partial file |

## Open questions

<!-- One bullet per open question; empty means: everything settled, spec-build may start -->

## Evidence

| AC    | Test | Status | Commit |
| ----- | ---- | ------ | ------ |
| AC-01 |      | open   |        |
| AC-02 |      | open   |        |
| AC-03 |      | open   |        |
| AC-04 |      | open   |        |
| AC-05 |      | open   |        |
| AC-06 |      | open   |        |
| AC-07 |      | open   |        |
| AC-08 |      | open   |        |
| AC-09 |      | open   |        |
| AC-10 |      | open   |        |
| AC-11 |      | open   |        |
| AC-12 |      | open   |        |
| AC-13 |      | open   |        |
| AC-14 |      | open   |        |
| AC-15 |      | open   |        |
| AC-16 |      | open   |        |
| AC-17 |      | open   |        |
| AC-18 |      | open   |        |
| AC-19 |      | open   |        |
| AC-20 |      | open   |        |
| AC-21 |      | open   |        |
| AC-22 |      | open   |        |

## Decisions

- 2026-12-01: Models reach the volume through jobs on the downloader endpoint (h3nry's approach), not a temporary pod — owner: no pod lifecycle and no orphaned pods.
- 2026-12-01: New catalog packages: SDXL fine-tunes, Flux.1 dev, SD 3.5 Large, Qwen-Image — owner, after reviewing the open models and their licenses.
- 2026-12-01: Every catalog package shows its strengths, locally and on RunPod — owner: the user picks a model by what it is good at.
- 2026-12-01: Pixel-art LoRAs for Flux.1 dev and Qwen-Image; no Civitai links, fixed catalog only — owner.
- 2026-12-01: The Hugging Face token lives in the keychain and goes only into the download job that needs it — owner: it is stored on no RunPod resource.
