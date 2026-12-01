---
status: todo
created: 2026-12-01
size: L
mode: shell
design: [pincel.md §11, pincel.md §15 (2026-11-06 ComfyUI), pincel.md §15 (2026-12-01 RunPod Serverless)]
depends_on: [comfyui-connect, comfyui-generate, comfyui-generate-pixel, ai-upscale, ai-upscale-refine]
---

# ComfyUI on RunPod Serverless

## Context

Pincel generates with a ComfyUI server on the user's own computer (`comfyui-connect`, `comfyui-install`). Larger models (Flux.1 dev, SD 3.5 Large, Qwen-Image) need 24 GB of GPU memory or more, which most users do not have. The owner wants Pincel to also generate on rented GPUs at RunPod (owner request 2026-12-01).

Pincel uses **RunPod Serverless**: a worker starts when a job arrives, and RunPod bills per second until the worker has stopped. The design follows the owner's own RunPod project `daniel-rck/h3nry` (owner 2026-12-01): a generation endpoint running ComfyUI, a cheap downloader endpoint that manages the models, and one network volume both mount. Pincel publishes the two container images itself; the generation image reports ComfyUI's step progress and the GPU a job ran on. Pincel creates the endpoints and the volume with the user's RunPod API key, which it keeps in the system keychain (Decision Log 2026-12-01).

This spec covers the server choice, the setup, the model list and generating through RunPod. `comfyui-runpod-models` adds and removes catalog models on the volume. Desktop only, like every ComfyUI feature.

## Terms

| Term | Meaning |
| ---- | ------- |
| Generation endpoint | The RunPod Serverless endpoint that runs ComfyUI with Pincel's generation image |
| Downloader endpoint | The RunPod Serverless endpoint that runs Pincel's downloader image on the cheapest worker type that can mount the volume; it lists the volume's models and, with `comfyui-runpod-models`, adds and removes them |
| Volume | The RunPod network volume both endpoints mount; it holds the models |
| RunPod setup | A network volume named "pincel-…" together with the endpoints named "pincel-…" that mount it; a setup missing one of its endpoints is incomplete (AC-14) |
| Model list | The models on the volume as the downloader endpoint last reported them, kept in the app config dir |
| GPU tier | One of three choices: "24 GB", "48 GB", "80 GB" — each a fixed set of RunPod GPU types with that much memory or more, shown with the lowest and highest hourly price among them |
| Job | One request to an endpoint: for generation, a built-in workflow plus its input images |
| Request size | The size of a job's request body as sent, JSON and base64 encoding included |
| Estimated cost | For one generation, AI Upscale or refine pass: (the sum of its jobs' execution times + the delay time of its first job if that job found the worker cold + the endpoint's idle timeout, once) × the hourly price of the GPU the jobs ran on |

## Scope

### In scope

- "RunPod" as the fifth server choice in Tools ▸ Image generation…, next to Automatic, Existing installation, Custom URL and Managed
- API key entry, check and storage in the system keychain; removing the key
- Setup: GPU tier, data center, volume size, idle timeout; Pincel creates the volume and both endpoints, adopts a setup it finds in the account, updates and removes it
- Status: tier, data center, volume size and use, idle timeout, worker state, account balance, the model list
- The model list from the downloader endpoint ("Refresh models")
- Two container images, the generation image and the downloader image, built and published by Pincel's CI with every release that changes them
- Every existing generation feature through the generation endpoint: the Generate panel in Image mode (`comfyui-generate`) and Pixel mode (`comfyui-generate-pixel`), AI Upscale and its refine pass (`ai-upscale`, `ai-upscale-refine`), and the agent tools `gen.image`, `gen.models`, `gen.upscale`
- Queue state, step progress, Cancel and the estimated cost per generation
- English and German strings

### Out of scope

- RunPod Pods (rented machines running the normal ComfyUI) — because the owner chose Serverless: nothing keeps running and billing after use (2026-12-01)
- Adding and removing models — because `comfyui-runpod-models` does that
- A live preview image during a RunPod generation — because the job status carries text, not images; step progress is shown instead
- Other cloud providers — because the owner asked for RunPod; another provider gets its own spec
- Using RunPod and a local server at the same time — because the owner chose RunPod as one more server choice, so one server is active at a time (2026-12-01)
- Spending limits — because the owner chose only the idle timeout as the automatic cost limit (2026-12-01); RunPod's own account spend limit stays in place
- The PWA — because, as in `comfyui-connect`, a browser page cannot reach RunPod's API past the webview's CSP and cannot keep a key in the system keychain

## Acceptance criteria

- [ ] AC-01 (always): The editor's server choice offers RunPod as a fifth option in the desktop app; choosing it shows the notice "Images and prompts are sent to RunPod".
- [ ] AC-02 (event): When the user enters a RunPod API key and clicks "Check key", then the editor checks it against RunPod and either stores it in the system keychain and shows the account balance, or shows "API key rejected" (unauthorized), "This key lacks permissions: <list>" (a permission the setup needs is missing) or "RunPod not reachable"; a permission is missing when RunPod refuses one of the check's calls (list endpoints, volumes, templates), and the list names those areas; the key appears in no settings file, no log line and no text shown in the UI.
- [ ] AC-03 (error): If no system keychain is available, or reading the key from it fails, then the RunPod option shows "Cannot use the system keychain — RunPod needs it to keep the API key" and RunPod is not usable.
- [ ] AC-04 (event): When the user clicks "Remove key", then the key is deleted from the keychain and the RunPod status shows "No API key"; the RunPod setup stays in the account; if the keychain refuses the deletion, the dialog says so and the key stays usable.
- [ ] AC-05 (event): When a valid key is stored and the account holds RunPod setups (made on another computer or before a reinstall), then the editor uses the one its settings record, else the only one, else the one the user picks from a list, and shows its status (AC-09) instead of the setup form.
- [ ] AC-06 (state): While a valid key is stored and the account holds no RunPod setup, the dialog offers a setup form: GPU tier (with its price range per hour), data center (only those where RunPod lists Serverless GPUs of the chosen tier and network volumes; none: "No data center offers this tier right now"), volume size (20–1000 GB, default 100 GB, with its monthly cost) and idle timeout (5 s – 30 min, default 3 min); each volume named "pincel-…" without endpoints is offered for reuse, and choosing one fixes the data center and replaces the size field with its size.
- [ ] AC-07 (event): When the user clicks "Create", then the editor creates the volume (unless one is reused), the generation endpoint and the downloader endpoint, each with at most one worker, no always-on worker and the volume mounted; the generation endpoint gets the chosen tier, the chosen idle timeout and an execution timeout of 10 min per job; the dialog then shows the RunPod status.
- [ ] AC-08 (error): If creating any part fails, or the app is ended during creation, then the parts this attempt created are deleted (at the next start if the app was ended), and the dialog shows RunPod's message and Retry, which starts the creation over; a part whose deletion fails is listed with its RunPod id and a "Delete" button.
- [ ] AC-09 (state): While RunPod is the server choice and the setup exists, the dialog shows the GPU tier, data center, volume size and space used, idle timeout, worker state ("No worker running", "Worker starting", "Worker ready", "Generating"), account balance and the model list; the worker state counts jobs from any computer and is read every 10 s while the dialog is open; the balance is read when the dialog opens and after every job; a value that cannot be read shows "—" with "RunPod not reachable".
- [ ] AC-10 (state): While the model list holds no generation model (a checkpoint, or every file of a separate-file package from `comfyui-runpod-models`), the dialog shows "No model installed", Generate in the panel and Refine are disabled, and `gen.image` and `gen.upscale` with refine fail with "no model installed"; while it holds no upscale model, AI Upscale behaves as `ai-upscale` AC-04 requires; `gen.models` always answers with what the list holds.
- [ ] AC-11 (event): When the user clicks "Refresh models", or the setup is adopted (AC-05), then the downloader endpoint lists the model files on the volume and the model list is replaced by that list; if the listing fails or its worker does not start within 5 min, the previous list stays and the dialog shows "Could not list the models: <reason>".
- [ ] AC-12 (event): When the user changes the idle timeout or the GPU tier, then the generation endpoint is updated in place; only tiers RunPod lists for Serverless in the volume's data center can be chosen; if the update fails, the previous values stay and the dialog shows RunPod's message.
- [ ] AC-13 (event): When the editor connects to a setup whose endpoints run images from an older Pincel version than its own pins, then it updates both endpoints to its pinned images once no job of this app is queued or running; images from a newer Pincel version are kept; if the update fails, the endpoints keep their images and the dialog shows RunPod's message.
- [ ] AC-14 (error): If a part of the RunPod setup was deleted outside Pincel (on runpod.io), then the status shows "RunPod setup incomplete: <part> is missing" with "Repair", which recreates only the missing endpoints; if the volume is missing, "Set up again" deletes the remaining endpoints and shows the setup form.
- [ ] AC-15 (event): When a generation, an AI Upscale or a refine pass starts while RunPod is the server choice, then the editor sends the same workflow and inputs it sends to a local server — one job per generation (all variants together), and one job per refine tile, each sent once the previous one has finished (`ai-upscale-refine` AC-04) — and handles the results as for a local server: the same variants, previews, Apply, layer and undo step as in `comfyui-generate` AC-10 – AC-12 and `ai-upscale`.
- [ ] AC-16 (state): While a RunPod job waits, the panel shows "Waiting for a GPU… <time since the job was sent>"; while it runs, the step progress ("Step 12 / 30") as the worker reports it, else "Generating…"; no preview image is shown.
- [ ] AC-17 (event): When the user cancels a RunPod generation, closes its tab, or a `gen.*` call times out (`mcp-live-desktop` AC-19), then its queued and running jobs are cancelled on RunPod and nothing is added; a job that finished meanwhile is discarded.
- [ ] AC-18 (event): When a RunPod generation finishes, then the panel shows its estimated cost and run time ("≈ $0.03 · 41 s on RTX 4090"; amounts under one cent read "< $0.01", others are rounded to the cent); for a refine pass the costs of its tiles are added up; the `gen.image` and `gen.upscale` results contain the same values.
- [ ] AC-19 (error): If a job's request size would exceed 10 MB, then nothing is sent and the panel shows "Too large for RunPod — use a smaller selection or a smaller image"; `gen.*` calls fail with the same message in English.
- [ ] AC-20 (error): If RunPod refuses a job because the key is no longer valid, the balance is used up or requests are rate-limited, then the generation fails with "API key rejected", "RunPod balance is empty" or "RunPod is busy — try again in <seconds> s", and Generate works again.
- [ ] AC-21 (error): If a job fails on the worker, then the generation fails with the worker's message; an out-of-GPU-memory error reads as in `comfyui-generate` AC-15; a model the worker cannot find reads "<model> is not on the RunPod volume — refresh the models"; a job RunPod ends at the endpoint's execution timeout reads "RunPod stopped the job after <minutes> min"; a result that is missing, holds fewer images than requested or cannot be decoded is handled as in `comfyui-generate` AC-15.
- [ ] AC-22 (error): If RunPod cannot be reached during a generation, then the generation fails with "RunPod not reachable", and once RunPod answers again the editor cancels that job or discards its result.
- [ ] AC-23 (state): While RunPod jobs of this app are queued or running, switching the server choice, changing the tier and removing the setup are disabled.
- [ ] AC-24 (event): When the app quits while RunPod jobs of this app are queued or running, then it cancels them on RunPod, waiting at most 5 s for RunPod's answer.
- [ ] AC-25 (event): When the user clicks "Remove RunPod setup" and confirms, then both endpoints are deleted; the volume is deleted only if the user also ticks "Delete the volume and its models"; a part whose deletion fails is listed with its RunPod id and "Delete"; a kept volume stays listed with its monthly cost and is offered for reuse by the next setup (AC-06).
- [ ] AC-26 (always): The RunPod part of the dialog, the panel's RunPod states and all RunPod errors are translated in English and German.
- [ ] AC-27 (always, CI: release): The release pipeline publishes the generation image and the downloader image under the tags this Pincel version pins, and the generation image starts ComfyUI with every node type the built-in workflows use.
- [ ] AC-28 (state, manual: needs a RunPod account with credit and a model on the volume): With SDXL base on the volume and the 24 GB tier, "a red apple on a table" returns four images showing an apple, the panel shows step progress and a cost, and four minutes after the last job the dialog shows "No worker running".

## Technical notes

- **RunPod API.** Management through RunPod's REST API (v2, `https://api.runpod.io/v2`): endpoints, network volumes, templates, the GPU and data center catalogs. Jobs through `https://api.runpod.ai/v2/<endpoint>/run`, `/status/<id>`, `/cancel/<id>`, `/health`. Bearer key, `reqwest` in `pincel-tauri`, never from the webview. Permissions the key needs: serverless, volumes and templates read/write. Check the API base and the limits against RunPod's documentation when building — they were read on 2026-12-01.
- **Generation image.** `runpod/worker-comfyui:<pinned>-base` with Pincel's pinned ComfyUI release, `extra_model_paths.yaml` pointing at `/runpod-volume/models/<kind>/` for every folder the catalog uses (`checkpoints`, `diffusion_models`, `text_encoders`, `vae`, `loras`, `upscale_models`), and the handler patch from h3nry (`src/patch_handler.py`) that forwards ComfyUI's progress messages through `progress_update` and marks each result with the GPU (`nvidia-smi`) and whether the worker was cold. Request `{"input": {"workflow", "images": [{"name", "image"}]}}`, result `output.images[]` as base64. The pinned ComfyUI replaces the node-type check of `comfyui-connect` AC-11; CI starts it with `--quick-test-for-ci --cpu` and checks the node types (AC-27).
- **Downloader image.** `python:3.12-slim` with `runpod` and `wget`, a handler like h3nry's `downloader/handler.py`. Here one job: `{"input": {"list": true}}` → files under `models/` with size, and the volume's used and total space. `comfyui-runpod-models` adds the download and remove jobs. Endpoint on a CPU worker; where RunPod offers no CPU worker with network volumes in the data center, the cheapest GPU.
- **Images** go to the GitHub Container Registry of `amigo-labs`, public, tagged with the Pincel version that changed them; a table in the code pins the tags.
- **Limits** (RunPod, 2026-12-01). `/run` body at most 10 MB; results kept 30 min. Pincel polls `/status` once per second while a job is open.
- **Prices.** A table in the code: GPU type → hourly price, dated; tiers list their GPU types. A GPU the worker reports that is not in the table is priced at the tier's highest price, so the estimate does not undercount. Prices are updated with Pincel releases; the label says "≈" and the dialog shows the real balance.
- **Settings.** Endpoint ids, volume id, data center, tier and idle timeout in `comfyui.json`; the key only in the keychain (`keyring`, service "Pincel", account "runpod").
- **Tests.** Rust tests against a mock RunPod API (management, jobs, queue, progress, errors, rate limit); Playwright against the mocked Tauri bridge; the images in the CI job that builds them; AC-28 manual.

## Edge cases

| Scenario | Expected behavior |
| -------- | ----------------- |
| No GPU of the chosen tier is free | The job stays "Waiting for a GPU…" with the elapsed time; the user can cancel (AC-16, AC-17) |
| Two computers share the setup and generate at the same time | Their jobs queue at the one worker and run one after the other; each sees "Waiting for a GPU…" while the other's job runs |
| Refine pass with 24 tiles | 24 jobs, each sent when the previous one finished; the worker stays warm between them, so the model loads once; Cancel or a failed tile stops the pass with no job left queued (`ai-upscale-refine` AC-08, AC-09) |
| Generation finishes while the dialog is closed | Balance and worker state refresh the next time the dialog opens (AC-09) |
| User switches from RunPod back to Managed (no jobs running) | The setup stays; idle endpoints cost nothing, the volume keeps its monthly cost, shown in the dialog |
| The account holds two setups named "pincel-…" | The editor uses the one recorded in its settings; without a record it lists them and the user picks one |
| A job's result is fetched after RunPod dropped it (over 30 min) | "The result has expired" (AC-21 as a missing result) |
| Two computers with different Pincel versions share the setup | The newer version's images stay; the older version runs on them (AC-13) |
| The balance is empty when the user clicks Create | RunPod refuses; its message shows with Retry (AC-08) |

## Assumptions

| Assumption | Reason | Risk |
| ---------- | ------ | ---- |
| At most one worker per endpoint | Queued jobs then run on one warm worker with the model loaded once (h3nry); a second worker would add its own cold start and cost | Two computers generating at once wait for each other |
| Idle timeout 3 min by default, 5 s – 30 min | Owner 2026-12-01: the next generation within three minutes needs no cold start; three idle minutes on a 24 GB GPU cost about $0.03. 5 s is RunPod's console default, 30 min bounds a forgotten setting | Users generating rarely pay three idle minutes each time |
| Tiers 24, 48 and 80 GB | 24 GB runs SDXL, Flux.1 and SD 3.5 in fp8; 48 GB leaves room for Qwen-Image and large batches; 80 GB for upscale refine on big images | A model that needs another size is served by the next tier up |
| Volume 20–1000 GB, default 100 GB | 100 GB holds the whole extended catalog (about 70 GB); 20 GB holds one SDXL model with room for its LoRA and partial downloads; above 1 TB a volume costs more per month than most users spend on generating | A user with many own models resizes on runpod.io |
| Estimated cost includes the idle timeout for every job | It is the charge when no next job follows (h3nry's formula, owner 2026-12-01) | Quick follow-up generations show more than they cost; RunPod's billing stays authoritative and the dialog shows the balance |
| 5 s to cancel on quit | Quitting must not hang; RunPod answers a cancel within a second | A job cancelled late keeps running until the worker notices; it costs its run time |
| Execution timeout 10 min per job | A batch of eight 1024² images or one refine tile takes well under a minute on the 24 GB tier; a hung worker stops billing after 10 min | A very large job on a slow GPU is cut off with AC-21's message |
| Pincel publishes public images on GHCR | End users cannot build images from a repository on RunPod; h3nry's GitHub build works only for its owner | An image pull from GHCR is slower than from Docker Hub on a cold worker |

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
| AC-23 |      | open   |        |
| AC-24 |      | open   |        |
| AC-25 |      | open   |        |
| AC-26 |      | open   |        |
| AC-27 |      | open   |        |
| AC-28 |      | open   |        |

## Decisions

- 2026-12-01: RunPod Serverless, not Pods — owner, after comparing start-up time and billing: nothing keeps running after use.
- 2026-12-01: RunPod is a fifth server choice, not a second target next to the local server — owner; one active server keeps the panel, `gen.*` and the model list unambiguous.
- 2026-12-01: Pincel creates the endpoints and the volume itself — owner: users should not configure RunPod by hand.
- 2026-12-01: The design follows the owner's project `daniel-rck/h3nry`: a generation endpoint, a downloader endpoint on the cheapest worker, one volume, an image that reports step progress and its GPU, and h3nry's cost formula — owner. Its handler patch and downloader are the owner's own code.
- 2026-12-01: Pincel publishes both images on GHCR — end users cannot use RunPod's build-from-GitHub, which needs access to the repository.
- 2026-12-01: The API key lives in the system keychain through the `keyring` crate (new dependency, Decision Log 2026-12-01) — owner: no plain-text secret on disk.
- 2026-12-01: Idle timeout 3 min by default — owner.
- 2026-12-01: Access is protected by the RunPod API key; the token proxy considered for Pods is not needed, because a Serverless endpoint accepts only authenticated requests.
- 2026-12-01: Fixed GPU tiers — owner: three choices are easier than RunPod's full GPU list, and the job's real GPU prices the cost.
- 2026-12-01: A second computer with the same key adopts the existing setup — owner: models are stored and paid for once.
