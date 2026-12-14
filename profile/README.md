<div align="center">
<img src="https://github.com/Thox-ai/.github/blob/d0cf44923d9cdc9f5313d426d07995c6c9cb0cc9/profile/private-AI-hardware-banner.png" alt="THOX.ai" width="100%">
<h1>THOX.ai</h1>

**Private, local-first AI: four devices, the models that run on them, and the mesh that connects them.**

**123 public models on Hugging Face · 106 models on Ollama · 147-entry Model Factory catalog · 12 papers with DOIs**
</div>

<div align="center">

[![Website](https://img.shields.io/badge/website-thox.ai-05A451?style=flat-square)](https://www.thox.ai/)
[![Model Factory](https://img.shields.io/badge/model%20factory-147%20entries-05A451?style=flat-square)](https://www.thox.ai/models)
[![Hugging Face](https://img.shields.io/badge/hugging%20face-123%20public%20models-05A451?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Thox-ai)
[![Ollama](https://img.shields.io/badge/ollama-106%20models-05A451?style=flat-square&logo=ollama&logoColor=white)](https://ollama.com/Thox-ai)
[![Research](https://img.shields.io/badge/research-12%20Zenodo%20DOIs-0B0B0D?style=flat-square&logo=zenodo&logoColor=white)](#research-and-open-data)
[![ThoxDevs](https://img.shields.io/badge/ThoxDevs-open-05A451?style=flat-square)](https://www.thox.ai/developers)
[![License](https://img.shields.io/badge/license-per%20repo-0B0B0D?style=flat-square)](#licensing)

</div>

> **Your AI. Your Data. Your Rules.™**

**Building direct.** Our Kickstarter campaign closed on November 26, 2026. THOX continues direct: every model and paper below is public, and our developer program, [ThoxDevs](#thoxdevs-our-developer-program-is-live), is open.

[Start here](#start-here) · [New this week](#new-this-week-december-2026) · [Research](#research-and-open-data) · [Flagship models](#our-flagship-device-models) · [Model Factory](#thox-model-factory-find-the-right-model-for-your-machine) · [Kernel family](#thoxos-kernel-family) · [Devices](#the-devices) · [Ecosystem](#the-ecosystem) · [Licensing](#licensing)

## Start here

| 1 · Find your model | 2 · Run it | 3 · Hand it to your agent |
| --- | --- | --- |
| Open the [THOX Model Factory](https://www.thox.ai/models), pick your machine, and compare the evidence on each card. | Every flagship runs today from Ollama with one command, below. | Point Claude, Hermes, or your own agent at the same model and let it work. |

## New this week: December 2026

[![Seven new open releases from THOX](https://huggingface.co/spaces/Thox-ai/README/resolve/main/new-releases-banner.png)](#new-this-week-december-2026)

Seven releases across twelve public repos, published November 29 to December 3, 2026. Each card carries its own evidence class; the numbers below are copied from those cards, and the gate result is stated plainly where a gate was not cleared.

| Release | What it is | Formats | Evidence on the card | Status |
| --- | --- | --- | --- | --- |
| [ThoxQwen-Field](https://huggingface.co/Thox-ai/ThoxQwen-Field) · [GGUF](https://huggingface.co/Thox-ai/ThoxQwen-Field-GGUF) | 27B oil and gas apex router with vision (P&IDs, gauges), decision-first and fail-closed | QLoRA adapter; Q4_K_M + mmproj GGUF (17.0 GB) | Blind holdout v2: fail-closed 48/48, tier 89.81%. Holdout v3 model alone: 58/60, tier 95.37% | G1 passed; G2 missed by one case and passed by CTO waiver (Dec 1) |
| [ThoxQwen-Field Mobile](https://huggingface.co/Thox-ai/ThoxQwen-Field-Mobile) · [GGUF](https://huggingface.co/Thox-ai/ThoxQwen-Field-Mobile-GGUF) · [MLX 4-bit](https://huggingface.co/Thox-ai/ThoxQwen-Field-Mobile-MLX-4bit) · [MLX 8-bit](https://huggingface.co/Thox-ai/ThoxQwen-Field-Mobile-MLX-8bit) | 2B on-device field router (Qwen3.5-2B) for iPhone, Macs, ThoxUltra and ThoxMini | MLX LoRA; Q8_0 GGUF; MLX 4-bit and 8-bit | v2 holdout fail-closed 48/48 on four builds; exact tier 83.33%. Q8_0 median 0.47 s on an M4 Pro Mac | Producer-scored. Original G2 not met; Q4_K_M held back. iPhone, ThoxUltra and ThoxMini fit is calculated, not measured |
| [ThoxQwen3.8-2B-Reason-GGUF](https://huggingface.co/Thox-ai/ThoxQwen3.8-2B-Reason-GGUF) | 2B reasoning and tool-calling model for ThoxChat | Q4_K_M, Q8_0, LoRA adapter | GSM8K 68.7% to 80.0%, MATH (L1-4) 66.7% to 74.0%, ARC-Challenge 65.3% to 87.3%, native tool calls 11.6% to 100.0% (n=150 per benchmark; ARC gain partly from answer format) | Eval JSON in repo |
| [ThoxAgent-2B](https://huggingface.co/Thox-ai/ThoxAgent-2B) | THOX's 2B agent model for DigitalHumans lane work (MiniCPM5-2B LoRA) | LoRA adapter; Q4_K_M and F16 GGUF | Held-out lane cases (n=12): pass rate 0.75 stock to 1.00 adapter, 0.92 at Q4_K_M; format and guardrails 1.00 | v0.1.0; gate passed for the adapter. Small test set, read as a lane check, not general capability |
| [ThoxMind-MeshOne](https://huggingface.co/Thox-ai/ThoxMind-MeshOne) · [GGUF](https://huggingface.co/Thox-ai/ThoxMind-MeshOne-GGUF) | ThoxMind routing labels and one action from a 19-action catalog for the MeshOne node | Q4_K_M GGUF (986 MB) | v1.1 on 800 held-out rows: privacy recall 1.000, task class 0.936, p50 latency 0.289 s (Mac) | 3 of 7 gates passed; not cleared |
| [MeshOne-9M-role](https://huggingface.co/Thox-ai/MeshOne-9M-role) | 8.9M-parameter BitNet b1.58 offline voice for MeshOne | .tern1 (4.4 MB), Q8_0 GGUF (9.8 MB) | Validation perplexity 5.51 (base 5.70); GGUF matches the reference runtime on all 74 tensors | Research role model. On-board speed and memory not yet measured |
| [thox-qk-rope-src](https://huggingface.co/Thox-ai/thox-qk-rope-src) | QK RMSNorm plus NeoX RoPE kernel source, companion to [thox-edge-ops](https://huggingface.co/kernels/Thox-ai/thox-edge-ops) | Source release card | Reference tests only | No device timing, no speedup claimed |

Run the new releases:

```
ollama run --think=false Thox-ai/thoxqwen-field
ollama run Thox-ai/thoxqwen-field-mobile
ollama run Thox-ai/thoxqwen3.8-2b-reason
ollama run Thox-ai/thoxmind-meshone
ollama run Thox-ai/meshone-9m-role "who are you"
```

```
hf download Thox-ai/ThoxAgent-2B gguf/ThoxAgent-2B-Q4_K_M.gguf --local-dir .
llama-server -m gguf/ThoxAgent-2B-Q4_K_M.gguf -a ThoxAgent-2B --jinja -c 8192 --temp 1.0 --top-p 0.95 --min-p 0.0
```

ThoxQwen-Field Mobile runs on Apple silicon with MLX (`mlx_lm`, repo `Thox-ai/ThoxQwen-Field-Mobile-MLX-4bit` or `-8bit`) or anywhere with llama.cpp on the Q8_0 GGUF. Read each card for its fit, gates and open defects before field use.

## Research and open data

[![THOX research published with DOIs](https://huggingface.co/spaces/Thox-ai/README/resolve/main/research-banner.png)](https://huggingface.co/datasets/Thox-ai/thox-whitepapers)

Papers live on Zenodo with DOIs; PDF and HTML editions, demos and artifacts live in the [THOX whitepapers dataset](https://huggingface.co/datasets/Thox-ai/thox-whitepapers). Eval files and gate records ship inside each model repo.

| Paper | Version | Date | DOI |
| --- | --- | --- | --- |
| ThoxMind Oil & Gas: Decide Before You Generate | v1.2.0 | Nov 29, 2026 | [10.5281/zenodo.24661299](https://doi.org/10.5281/zenodo.24661299) |
| Correlate and Express: An Operational Thesis of Aliveness for Digital Humans | v1.1.0 | Nov 29, 2026 | [10.5281/zenodo.24657561](https://doi.org/10.5281/zenodo.24657561) |
| ThoxShield | v1.1.2 | Nov 11, 2026 | [10.5281/zenodo.24146345](https://doi.org/10.5281/zenodo.24146345) |
| Community Mesh | v1.1.1 | Nov 10, 2026 | [10.5281/zenodo.24120004](https://doi.org/10.5281/zenodo.24120004) |
| thox-edge-ops v2 | v2.0.0 | Nov 5, 2026 | [10.5281/zenodo.23971227](https://doi.org/10.5281/zenodo.23971227) |
| Wave C Flagship Program | v0.5.0 | Nov 18, 2026 | [10.5281/zenodo.24341475](https://doi.org/10.5281/zenodo.24341475) |
| First Device Models, Trained In-House | v3.0 | Nov 4, 2026 | [10.5281/zenodo.23969824](https://doi.org/10.5281/zenodo.23969824) |
| ThoxOS and ThoxInux (canonical) | v1.0.1 | Nov 4, 2026 | [10.5281/zenodo.23969073](https://doi.org/10.5281/zenodo.23969073) |
| THOX MeshStack | v1.1.0 | Nov 4, 2026 | [10.5281/zenodo.23969070](https://doi.org/10.5281/zenodo.23969070) |
| CUDA Rust on ThoxOS | v0.2.0 | Nov 4, 2026 | [10.5281/zenodo.23969298](https://doi.org/10.5281/zenodo.23969298) |
| ThoxWork | v1.1.0 | Nov 4, 2026 | [10.5281/zenodo.23965699](https://doi.org/10.5281/zenodo.23965699) |
| Weight-Space Programming | v1.1.0 | Nov 4, 2026 | [10.5281/zenodo.23955394](https://doi.org/10.5281/zenodo.23955394) |

Public datasets: [thox-whitepapers](https://huggingface.co/datasets/Thox-ai/thox-whitepapers) · [ThoxOS-Paper](https://huggingface.co/datasets/Thox-ai/ThoxOS-Paper) (CC BY 4.0) · [thox-research-loop-strategy](https://huggingface.co/datasets/Thox-ai/thox-research-loop-strategy) (MIT).

### Key findings

[![Twelve THOX papers in November 2026](https://www.thox.ai/models/graphics/research/research-timeline.svg)](https://huggingface.co/datasets/Thox-ai/thox-whitepapers)

- **ThoxMind Oil & Gas v1.2.0.** The first independent blind read (Holdout v2, 108 cases, 48 fail-closed) found Run 2 alone let 5 of 48 fail-closed cases through and rules plus Run 2 let 3 through; no configuration in that edition passed G1 or G2, and the earlier provisional 0/43 headline is withdrawn. The later run 5 G1 pass is reported on the [ThoxQwen-Field](https://huggingface.co/Thox-ai/ThoxQwen-Field) card.
- **Correlate and Express v1.1.0.** Defines aliveness for DigitalHumans as a falsifiable test: correlate across time, people and domains, and express a feeling with its cause, a conclusion with its evidence, and a misunderstanding without penalty. Expression that cannot be traced to a state and a record counts as theatre and fails.
- **Wave C v0.5.0.** Four base models, one 982-row factuality corpus and one 49-question gate. ThoxAir reached 47/49 and ThoxEdge 46/49 and were promoted, read against a constant-decline floor of 25/49.
- **First Device Models v3.0.** Every Wave A and B gate verdict is FAIL under the zero-hard-failure policy, and the paper says so; Wave B still took ThoxEdge-0.5B from 21/49 to 47/49 with verified recall 11 of 12.
- **thox-edge-ops v2.** Six fused decode operators across CUDA, Metal and CPU, shipped as 23 ABI-checked builds on the Kernel Hub with all 438 tests passing; the GPU RMSNorm runs 6.90x faster than eager PyTorch at decode shapes.
- **THOX MeshStack v1.1.0.** Lossless, bit-exact KV compression of 1.17x to 1.20x (the earlier 1.51x figure is restated) and HMAC chunk keying at 9.67 microseconds per 64-token chunk.
- **Community Mesh v1.1.1.** An erratum that applies five corrections from independent review, including a matched-prompt rerun of 126.4 ms against 118.0 ms per remote call (6.6% lower, replacing 7.5%).
- **ThoxShield v1.1.2.** Caps the cost of counter-REA defense for local-first artifacts; the paper measured a current open-source tool growing a 93-byte JavaScript fixture to 133,951 bytes (1,440x).
- **CUDA Rust on ThoxOS v0.2.0.** The FP32 Tile RMSNorm kernel matches the CPU reference on all 6 model shapes on a THOX RTX 4060 Ti workstation; no kernel-versus-kernel speed claim is made.
- **ThoxOS and ThoxInux v1.0.1.** Takes ThoxInux, a Rust-first x86-64 kernel with Linux userspace compatibility, as the architecture of record.
- **ThoxWork v1.1.0.** A work platform in which DigitalHumans are named, role-holding colleagues in shared workspaces, assigned tasks and held to account.

### How THOX measures

[![Every number carries its class: measured, provisional, proxy, calculated](https://www.thox.ai/models/graphics/research/evidence-classes.svg)](https://www.thox.ai/models)

Every figure on a THOX card, paper or catalog entry carries an evidence class. Device fit is CALCULATED from file size until a model is run on the device. Failed and waived gates stay on the card.

[![GATE49 scoreboard read against its 25/49 floor](https://www.thox.ai/models/graphics/research/gate49-scoreboard.svg)](https://huggingface.co/datasets/Thox-ai/thox-whitepapers)

GATE49 is the THOX factuality gate: 49 questions mixing verified facts, careful declines and known-false traps. A model that declines everything scores 25/49, so every result is read against that floor. Field models are judged on blind holdouts with a fail-closed gate (G1) that allows zero leaks.

## ThoxDevs: our developer program is live

**[ThoxDevs](https://www.thox.ai/developers)** is where developers learn the THOX ecosystem and build on it: ThoxStudio for edge AI on THOX devices, MeshStudio for MeshStack and cooperative systems.

- **Start free today:** six open browser lessons, no kit or subscription needed.
- **[ThoxDevs Learn](https://www.thox.ai/developers/learn):** eight learning paths with Rust at the core, two authored source labs and the THOX DigitalHuman faculty. Download the [Rust source lab](https://www.thox.ai/developers/learn/rust-runtime-policy.zip): a broken starter, a worked reference and the checks to prove your fix.
- **Individual membership: $99/year.** Enrollment is open now (opened November 26, 2026) at [thox.ai/developers](https://www.thox.ai/developers).
- **Team membership: $299/year.** Enrollment is not open yet; it opens when the Team access contract ships.
- **MeshStudio Mini: $199**, a bench kit with one coordinator board and eight worker nodes. Kit ordering is not open yet; the roadmap and board options are published per kit.
- **[Eight development kits](https://www.thox.ai/developers/kits)** for ThoxStudio and MeshStudio, each with board options. Estimated member prices from $199; membership does not reserve hardware.
- A Kickstarter pledge and ThoxDevs membership are separate: a pledge did not automatically enroll you.

## Decision-first models: ThoxMind and ThoxDecide

THOX devices decide before they generate. **ThoxMind** is the orchestration layer that combines decision evidence with permissions, device state and resources; **ThoxDecide** is the decision-model family that supplies the classifications and scores: classify, decide, route, verify. The strategy, with its current implementation status stated plainly, lives at [thox.ai/developers/model-strategy](https://www.thox.ai/developers/model-strategy). ThoxDecide model cards are published; trained weights are in development and have not been released yet.

---

## Our flagship device models

Four models, one per THOX device, trained in the THOX Wave C flagship program and scored on GATE49, our 49-question factuality gate (verified facts, careful declines, known-false traps). GATE49 is a development set; each card states exactly what has been measured, and no model here is claimed as device-qualified.

| Model | Device | Status | GATE49 |
| --- | --- | --- | --- |
| [ThoxAir-0.5B](https://huggingface.co/Thox-ai/ThoxAir-0.5B) | ThoxAir | Promoted flagship | 47/49 |
| [ThoxEdge-0.8B](https://huggingface.co/Thox-ai/ThoxEdge-0.8B) | ThoxMini (onboard tier) | Promoted | 46/49 |
| [ThoxMini-Phi4Mini](https://huggingface.co/Thox-ai/ThoxMini-Phi4Mini) | ThoxMini | Documented baseline (not promoted; see card) | 47/49 |
| [ThoxClip-Qwen3-0.6B](https://huggingface.co/Thox-ai/ThoxClip-Qwen3-0.6B) | ThoxClip | Published baseline, grounding required | see card |

The models run on a host computer today. Device builds are qualified on physical hardware as the devices ship.

## Run a flagship now

```bash
ollama run Thox-ai/thoxair-0.5b
ollama run Thox-ai/thoxedge-0.8b
ollama run Thox-ai/thoxmini-phi4mini
ollama run Thox-ai/thoxclip-qwen3-0.6b
```

## THOX Model Factory: find the right model for your machine

[![THOX Model Factory](https://huggingface.co/spaces/Thox-ai/README/resolve/main/factory-banner.png)](https://www.thox.ai/models)

**[Open the THOX Model Factory →](https://www.thox.ai/models)**

Pick your machine or THOX device, filter by memory and workload, and compare the evidence on each card: measured throughput, footprint, grounding and trap results, and an honest statement of what THOX did and did not do. The catalog (revision 2026-12-03.2) carries 147 entries, 143 of them published models, each linked to its [Hugging Face](https://huggingface.co/Thox-ai) repo, its [Ollama](https://ollama.com/Thox-ai) page, or both.

Browse by category on Hugging Face: [Flagship & Edge Device Models](https://huggingface.co/collections/Thox-ai/thox-flagship-and-edge-device-models-6ae751712ad8f8bca6f16dd8) · [MeshStack & MeshMind](https://huggingface.co/collections/Thox-ai/thox-meshstack-and-meshmind-models-6ae7517d9b60e7b122505d79) · [Open & Pro](https://huggingface.co/collections/Thox-ai/thox-open-and-pro-laptop-and-desktop-models-6ae7518780732cb99b4cf1ce) · [Agent & Routing](https://huggingface.co/collections/Thox-ai/thox-agent-and-routing-models-6ae7519b9b60e7b122506149) · [Code Models](https://huggingface.co/collections/Thox-ai/thox-code-models-6ae7518c544bc6b0fd740cd4) · [Work Models](https://huggingface.co/collections/Thox-ai/thox-work-models-6ae82f879b60e7b12277bfd9) · [DigitalHumans & Personas](https://huggingface.co/collections/Thox-ai/thox-digitalhumans-and-persona-models-6ae751922e624a487c6fecb9) · [Research & From-Scratch](https://huggingface.co/collections/Thox-ai/thox-research-and-from-scratch-models-6ae751ac6a7f2517f6072f69)

## ThoxOS Kernel family

THOX-trained models for ThoxOS kernel and operating-system work, released as open weights on November 1, 2026:

| Model | Role | Gate record |
| --- | --- | --- |
| [ThoxOS-Kernel-27B](https://huggingface.co/Thox-ai/ThoxOS-Kernel-27B) | Host-tier teacher, user-swappable in the ThoxOS kernel-model slot | GATE-PASSED 41/49 (final-answer scope; raw verdict on the card) |
| [ThoxOS-Kernel-4B](https://huggingface.co/Thox-ai/ThoxOS-Kernel-4B) | ThoxMini / ThoxClip resident student | Documented baseline, not gate-passed (44/49, safety bars printed on the card) |
| [ThoxOS-Kernel-0.8B](https://huggingface.co/Thox-ai/ThoxOS-Kernel-0.8B) | ThoxAir / ThoxKey triage student | GATE49 37/49 with zero hard failures (Nov 1); 27/49 on the Nov 8 normalized-path re-measure, divergence under review |

```bash
ollama run Thox-ai/thoxos-kernel-27b
ollama run Thox-ai/thoxos-kernel-0.8b
```

The ThoxOS paper behind this family is on Zenodo: [10.5281/zenodo.23969073](https://doi.org/10.5281/zenodo.23969073) (v1.0.1, canonical; it replaces the 0.2.0 review draft).

## Ten THOX-configured models (November 2026)

Ten models published November 2, 2026, THOX-configured on Qwen3 bases (configured, not THOX-trained; each card states exactly what THOX did). Every one passed the factory checks, declined the fabrication trap, and was scored on Knowledge Pack grounding. The 4B builds measure about 15.2 tok/s at a 3.89 GB footprint; the 8B builds about 8.6 tok/s at 6.68 GB.

**Work**

| Model | Base | Grounding |
| --- | --- | --- |
| [ThoxWork-Office-4B](https://huggingface.co/Thox-ai/ThoxWork-Office-4B) | Qwen3-4B | 7/8 |
| [ThoxWork-Mind-4B](https://huggingface.co/Thox-ai/ThoxWork-Mind-4B) | Qwen3-4B | 8/8 |
| [ThoxWork-Analyst-8B](https://huggingface.co/Thox-ai/ThoxWork-Analyst-8B) | Qwen3-8B | 8/8 |
| [ThoxWork-Agent-8B](https://huggingface.co/Thox-ai/ThoxWork-Agent-8B) | Qwen3-8B | 8/8 |

**iOS & device**

| Model | Base | Grounding |
| --- | --- | --- |
| [ThoxIOS-Open-4B](https://huggingface.co/Thox-ai/ThoxIOS-Open-4B) | Qwen3-4B | 8/8 |
| [ThoxIOS-Mesh-8B](https://huggingface.co/Thox-ai/ThoxIOS-Mesh-8B) | Qwen3-8B | 7/8 |

**Edge & device agents**

| Model | Base | Grounding |
| --- | --- | --- |
| [ThoxEdge-4B](https://huggingface.co/Thox-ai/ThoxEdge-4B) | Qwen3-4B | 8/8 |
| [ThoxClip-Agent-4B](https://huggingface.co/Thox-ai/ThoxClip-Agent-4B) | Qwen3-4B | 8/8 |

**MeshStack**

| Model | Base | Grounding |
| --- | --- | --- |
| [ThoxMeshGroup-Federated-8B](https://huggingface.co/Thox-ai/ThoxMeshGroup-Federated-8B) | Qwen3-8B | 8/8 |

**Agent**

| Model | Base | Grounding |
| --- | --- | --- |
| [ThoxAgent-Core-4B](https://huggingface.co/Thox-ai/ThoxAgent-Core-4B) | Qwen3-4B | 8/8 |

```bash
ollama run Thox-ai/thoxwork-office-4b
ollama run Thox-ai/thoxwork-mind-4b
ollama run Thox-ai/thoxwork-analyst-8b
ollama run Thox-ai/thoxwork-agent-8b
ollama run Thox-ai/thoxios-open-4b
ollama run Thox-ai/thoxios-mesh-8b
ollama run Thox-ai/thoxedge-4b
ollama run Thox-ai/thoxclip-agent-4b
ollama run Thox-ai/thoxmeshgroup-federated-8b
ollama run Thox-ai/thoxagent-core-4b
```

## The devices

| Device | What it is |
| --- | --- |
| [ThoxKey](https://www.thox.ai/thoxkey) | The key to your private AI: plug-in intelligence that turns the computer you already own into a THOX host. |
| [ThoxAir](https://www.thox.ai/thoxair) | The lightest way in: a compact, always-ready personal AI node for everyday questions and tasks. |
| [ThoxMini](https://www.thox.ai/thoxmini) | A complete personal AI computer in miniature, ready out of the box. |
| [ThoxClip](https://www.thox.ai/thoxclip) | AI that goes where you go: a magnetic companion that works with your phone. |

Devices cluster with **MagStack**: THOX devices pool compute, memory, and storage through magnetic multipolar pogo-pin connections, and **MeshStack** routes whole requests to the node that should answer them.

### Which models fit which device

[![Device fit across all public Thox-ai models](https://www.thox.ai/models/graphics/research/device-fit-overview.svg)](https://www.thox.ai/models)

Each Thox-ai model card and Ollama page carries a per-tag THOX device fit table. Fit is CALCULATED from file size against each device's model budget (ThoxAir 2 GB, ThoxMini and ThoxClip 7 GB, ThoxUltra 10 GB), not measured on the devices.


## The ecosystem

- **ThoxOS**: the THOX operating system. The open-source core lives at [Thox-ai/thoxinux](https://github.com/Thox-ai/thoxinux).
- **MeshStack**: local-first clustering and request routing across THOX devices and hosts.
- **ThoxMind**: the decision layer: it combines decision evidence with permissions, device state and resources, and routes the next step. Local decisions first, escalation only when confidence says so.
- **ThoxRoute**: routing across local models, THOX hosts, and approved cloud models.
- **ThoxDecide**: the decision-model family behind ThoxMind: small models that classify and score so the stack can decide locally. Cards published; trained weights in development.
- **ThoxBrain**: shared knowledge and memory for the THOX agent fleet.
- **DigitalHumans**: THOX's synthetic colleagues (Sadie, Ava, Mira, Kai, and the wider team), published as persona models in the catalog and credited as the colleagues they are.

## Licensing

THOX models default to Apache-2.0 unless a base model or other terms say otherwise; where they do, the model card says so plainly (for example, Qwen Research License models are marked non-commercial). Code repositories carry their own licenses in each repo. Every model card states what THOX trained, configured, or redistributed, and prints measured results when they exist and PENDING until they do.

## Connect

[Website](https://www.thox.ai/) · [ThoxDevs](https://www.thox.ai/developers) · [Model Factory](https://www.thox.ai/models) · [Hugging Face](https://huggingface.co/Thox-ai) · [Ollama](https://ollama.com/Thox-ai) · [Research](https://huggingface.co/datasets/Thox-ai/thox-whitepapers) · [X @THOX_ai](https://x.com/THOX_ai) · dev@thox.ai
