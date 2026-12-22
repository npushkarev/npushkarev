<p align="center">
  <img src="assets/hero_banner.svg" alt="Nikita Pushkarev — DevOps / SRE, Kubernetes and Local LLM Systems Engineer" width="100%">
</p>

<p align="center">
  <a href="https://npushkarev.github.io/kubernetes-map/"><img src="https://img.shields.io/badge/Live_Demo-Kubernetes_Atlas-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes Atlas"></a>
  <a href="https://huggingface.co/zerozik"><img src="https://img.shields.io/badge/Hugging_Face-zerozik_(420%2B_DL)-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://www.linkedin.com/in/npushkarev/"><img src="https://img.shields.io/badge/LinkedIn-npushkarev-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/strudelll"><img src="https://img.shields.io/badge/Telegram-%40strudelll-2CA5E0?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:nikita79194106849@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

**DevOps / SRE & Local LLM Systems Engineer** working at the boundary between **bare-metal Linux / Kubernetes infrastructure** and **low-level C/C++, Zig & CUDA inference code**. I design resilient, offline-first platforms with measured observability and contribute fixes upstream when distributed runtimes or GPU kernels break or leave performance on the table.

---

### 🚀 Flagship Projects

| Project | Domain | Highlights |
| --- | --- | --- |
| [**kubernetes-map**](https://github.com/npushkarev/kubernetes-map) · [**Live Atlas ↗**](https://npushkarev.github.io/kubernetes-map/) | **DevOps / SRE · K8s** | Interactive Kubernetes architecture guide modeled on a multi-DC banking platform: **10 interactive diagrams**, **32 incident scenarios** (`503`, `CrashLoopBackOff`, `FailedMount`, DC failover, Stand-In), **100 SRE interview Q&A**, downloadable SVG/PNG/PDF |
| [**dsv41-1214-dgx-spark-toolkit**](https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit) | **AI Infra · CUDA** | Reproducible 2× NVIDIA DGX Spark (`GB10`) stack for `DeepSeek-V4.1-Flash-1214` (`v1.5.2 + 0119–0122`): **`3,727 tok/s`** 50.5K / **`3,352 tok/s`** 119K cold prefill, **`215.4 tok/s`** edit, **`-314 MB`** GPU RAM, `0/300` refusals EXL3 overlay, `+2.125 GiB` `kdump` reclaim |
| [**titan2-linux**](https://github.com/npushkarev/titan2-linux) | **Linux Kernel** | Native **Linux 7.2** (Ubuntu 24.04 ARM64) bring-up on Unihertz Titan 2 (`MT6878`): Mali-G615 Panthor GPU, dual displays, **33 checkpatch-strict kernel drivers** & **9 mainline patch series** |
| [**tensorfold-dsv41-gb10-patches**](https://github.com/npushkarev/tensorfold-dsv41-gb10-patches) | **Zig · CUDA** | Archive of **55 custom Zig/CUDA patches** (`0069–0123`) targeting Blackwell `sm_121` tensor cores, RoCEv2 TP2 collectives & EXL3 kernels |
| [**ai395**](https://github.com/npushkarev/ai395) & [**icebook7-linux-fan**](https://github.com/npushkarev/icebook7-linux-fan) | **Linux Hardware** | Bare-metal enablement: AMD Strix Halo (`Ryzen AI Max+ 395`) Vulkan/ROCm inference stack & Ryzen laptop EC diagnostics / quiet fan control |
| [**BAUM-STORAGE-HACKATON**](https://github.com/npushkarev/BAUM-STORAGE-HACKATON) | **Storage Systems** | 🥇 **1st Place** — Baum Storage × F+ Tech Hackathon |

---

### 🔧 Open Source Impact

| Repository | Status | Core Contributions |
| --- | --- | --- |
| [**ashhart/TensorFold**](https://github.com/ashhart/TensorFold) (`2.8k★`) | **7 merged** · 1 open | Bit-exact Blackwell CUDA kernels (`fuse_dec` `7.6×`, `x3seg` `2.1×`, `router_group_rot` `1.2×`), RoCEv2 TP2 boot barrier & P-core pinning, DSML tool-call recovery, FP8 Engram WKV |
| [**MiaAI-Lab/DeepSeek-V4.1-2x-DGX-Sparks**](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) (`764★`) | **4 shipped** · 3 open | Boot-safe systemd supervision, RoCE boot barrier (`v1.4.1`), multi-stream CUDA race fix (`v1.4.3`), `C=1` preset, FP8 MoE prefill (`+21.2%` independently confirmed on `#257`) |
| [**conan-io/conan**](https://github.com/conan-io/conan) (`9.6k★`) | **1 merged** · 1 open | `clang-cl` C++23 / C++26 / `gnu++` `cppstd_flag` fix ([#19965](https://github.com/conan-io/conan/pull/19965)), `conan.tools.gnu.is_mingw()` helper ([#19963](https://github.com/conan-io/conan/pull/19963)) |
| [**ollama/ollama**](https://github.com/ollama/ollama) (`191k★`) | 2 open | `mlxrunner` affine quant shape validation ([#16661](https://github.com/ollama/ollama/pull/16661)), `gemma4` text-only config conversion ([#16663](https://github.com/ollama/ollama/pull/16663)) |
| [**Hugging Face (`zerozik`)**](https://huggingface.co/zerozik) (`420+ DL · 7★`) | **3 releases** | Ready-to-run EXL3 `2.9bpw mul1` checkpoint, `651 MB` drop-in abliterated overlay & reproducible 2× GB10 A/B benchmark dataset |

<details>
<summary><b>Full PR &amp; Release Ledger</b> (12 merged/shipped · 7 in review · 3 Hugging Face releases)</summary>

<br>

**[ashhart/TensorFold](https://github.com/ashhart/TensorFold)** — native Zig/CUDA/Metal/Vulkan LLM inference engine
- ✅ **merged** [#10373](https://github.com/ashhart/TensorFold/pull/10373) (via [#10443](https://github.com/ashhart/TensorFold/pull/10443)) — `dsv41-cuda`: opt-in native CUDA Engram `_fuse_dec` epilogue (`0` BF16 bit diffs on `sm_121a`, `5.8×–7.6×` faster than Triton, `361/361` tests)
- ✅ **merged** [#10346](https://github.com/ashhart/TensorFold/pull/10346) (via [#10446](https://github.com/ashhart/TensorFold/pull/10446)) — `server(dsml)`: recover valid `<invoke>` tool calls after self-aborted orphan parameter openers
- ✅ **merged** [#10347](https://github.com/ashhart/TensorFold/pull/10347) (via [#10435](https://github.com/ashhart/TensorFold/pull/10435)) — `exl3(x3seg)`: 100% bit-exact branchless `bf16_sq_f64` (`0/65,536` mismatches) & direct segment indexing (`1.78×–2.10×`, `39` regs)
- ✅ **merged** [#10348](https://github.com/ashhart/TensorFold/pull/10348) (via [#10437](https://github.com/ashhart/TensorFold/pull/10437)) — `dsv41(router_glue)`: pair gate/up rotations per warp in `router_group_rot` (`-50%` CTAs, `1.16×–1.20×`, `0` bit diffs)
- ✅ **merged** [#8461](https://github.com/ashhart/TensorFold/pull/8461) — `dsv41/tp(roce)`: sync ranks before boot collectives & propagate RoCE failures instead of fake `PoolExhausted` (credited in release notes)
- ✅ **merged** [#8395](https://github.com/ashhart/TensorFold/pull/8395) — `tp(roce)`: `TF_TP_ROCE_CPU=auto` hybrid P-core selection (`cpu_capacity`) with zero-collision `TF_TP_PLAN_PIN` pairing on GB10
- ✅ **merged** [#8410](https://github.com/ashhart/TensorFold/pull/8410) — `lanes(json_copy)`: strip consecutive tool line-number prefixes in lazy JSON shadow index for multi-line agent edits
- 🔄 **in review** [#10374](https://github.com/ashhart/TensorFold/pull/10374) — `dsv41-cuda`: opt-in FP8 E4M3 Engram `wkv` quantization & CUDA decode/`QMMA.16832` kernels (`-50%` VRAM vs BF16, `2.0×` decode @ `243 GB/s`)

**[MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks)** — 2× NVIDIA DGX Spark TP2 RoCEv2 recipe
- ✅ **merged** [#172](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/172) — `systemd/supervise.sh`: boot-safe Docker + worker wait and live container adoption
- ✅ **shipped (`v1.4.1`)** [#200](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/200) — RoCE boot barrier & `Agreement` check fixing `#158`
- ✅ **shipped (`v1.4.3`)** [#236](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/236) — `Kernels`-owned per-stream `PfdFp8Scratch` fixing `0026` multi-stream CUDA race under `PF_TBO=1`
- ✅ **shipped (`v1.4.3`)** [#171](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/171) — verified `C=1` + 4K prefill preset & GB10 P-core notes
- 🔄 **in review** [#257](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/257) — `patches 0119–0120`: opt-in FP8 `QMMA.16832` routed MoE EXL3 prefill + BF16 `down2` + TC router + persistent 4K ws (`3,727 tok/s` 50.5K; independently confirmed at `+21.2%` / `3,518 tok/s` on 49.5K by `@karypid`)
- 🔄 **in review** [#262](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/262) — `patch 0121`: 100% bit-exact `C=1` decode turbo (`router_gemv` `1.6–1.9×`, `x3ld_epi.down PD=2`, graphed `top_k` Markov, DSML orphan recovery)
- 🔄 **in review** [#263](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/263) — `patch 0122`: bit-exact native CUDA `fuse_dec` + `x3seg.rot_in` + paired `router_group_rot` + opt-in FP8 E4M3 Engram `W_K`/`W_V` (`-157.2 MB/rank`, `2.0×` decode)
- 📊 **benchmarks** [#170](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/issues/170) — full 2× DGX Spark `C=1` A/B knob matrix

**[conan-io/conan](https://github.com/conan-io/conan)** & **[ollama/ollama](https://github.com/ollama/ollama)**
- ✅ **merged** [conan#19965](https://github.com/conan-io/conan/pull/19965) — fix `cppstd_flag` for `clang-cl` in C++23 / C++26 / `gnu++` modes
- 🔄 **in review** [conan#19963](https://github.com/conan-io/conan/pull/19963) (+ [docs#4447](https://github.com/conan-io/docs/pull/4447)) — `conan.tools.gnu.is_mingw()` helper
- 🔄 **in review** [ollama#16661](https://github.com/ollama/ollama/pull/16661) — `mlxrunner`: validate affine quant params against packed tensor shapes
- 🔄 **in review** [ollama#16663](https://github.com/ollama/ollama/pull/16663) — `convert`: read top-level text fields for text-only `gemma4` configs

**[Hugging Face (`zerozik`)](https://huggingface.co/zerozik)**
- 🚀 **model** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit) — ready-to-run 1M-context EXL3 `2.9bpw mul1` checkpoint (`0/300` refusals)
- 🧩 **overlay** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit) — `651 MB` drop-in `L10–35 attn.wo_b` EXL3 `5.0 bpw mul1` overlay (`mean_roundtrip_nmse = 0.001152`)
- 📊 **dataset** [`zerozik/dsv41-1214-dgx-spark-benchmarks`](https://huggingface.co/datasets/zerozik/dsv41-1214-dgx-spark-benchmarks) — raw JSONL A/B throughput, 122K 3-needle, `T=1` prose & `15` GB10 CUDA kernel microbenchmarks

</details>

---

### ⚡ 2× NVIDIA DGX Spark (`GB10`, `sm_121`) Benchmark Highlights

<p align="center">
  <a href="https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit">
    <img src="assets/gb10_speed_dashboard.svg" alt="DeepSeek-V4.1-Flash-1214 on 2x NVIDIA DGX Spark GB10 Speed Dashboard" width="100%">
  </a>
</p>

| Metric (`DeepSeek-V4.1-Flash-1214`, `C=1`, `1M ctx`, `VISION=1`) | Baseline | **`v1.5.2 + 0119–0122`** | Verification |
| --- | ---: | ---: | --- |
| 🚀 **Cold Prefill (`50.5K` / `119.1K` 3-needle)** | `2,980` / `3,039` | **`3,727`** / **`3,352 tok/s`** | **`+25.0%`** · 3/3 PASS · `#257` confirmed `+21.2%` by `@karypid` |
| ✍️ **Prose (`T=1` high-think / `T=0` greedy)** | `59.5` / `78.6` | **`62.7`** (`67.2` pk) / **`82.6 tok/s`** | **`+5.4%`** · `dup8 = 0.0` |
| 💻 **Code (Executable Python / Prediction edit)** | `124.6` / `209.8` | **`127.7`** / **`215.4 tok/s`** | Compiled & passed tests · all-time records |
| 🧠 **Cluster Headroom & Cold Boot** | `4.9/4.2 GiB` (`419 s`) | **`10.6/9.2 GiB`** (**`303.6 s`**) | **`-28%` boot** · `2×1M` pool · `0` graph evicts |
| ✅ **Intelligence Gate & Cloud Parity** | 100% PASS | **100% PASS · `9/9` vs Cloud** | Blind head-to-head parity on math, Raft, Div1 DP, sec audit (`0/300` refusals) |

*Full reproducible scripts, presets & raw JSONL data: [`dsv41-1214-dgx-spark-toolkit`](https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit) · [`zerozik/dsv41-1214-dgx-spark-benchmarks`](https://huggingface.co/datasets/zerozik/dsv41-1214-dgx-spark-benchmarks).*

---

### 🏗️ Engineering Focus & Stack

- **DevOps / SRE & Cloud-Native:** Kubernetes multi-DC HA architecture, ingress/CNI/EndpointSlice troubleshooting, GitOps (Helm, Argo CD), CI/CD pipelines, Vault/OpenBao secrets automation, Prometheus/PromQL & SLO telemetry
- **Infrastructure & Automation:** Proxmox / VMware / bare-metal Linux clusters automated end-to-end with **Terraform + Ansible**, hardened for **offline / air-gapped** environments
- **Linux Internals & High-Speed Networking:** kernel driver development, scheduling, memory management, systemd supervision, dual-rail **200GbE ConnectX-7 RDMA / RoCEv2** tuning
- **Local AI Systems:** multi-node TP2 LLM serving (`1M` context), EXL3 quantization, Blackwell (`sm_121`) FP8/BF16 CUDA kernels, WhisperX/pyannote pipelines & Qdrant RAG

#### DevOps, SRE & Infrastructure
![Linux](https://img.shields.io/badge/Linux-36A215?style=for-the-badge&logo=linux&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Vault](https://img.shields.io/badge/Vault_%2F_OpenBao-000000?style=for-the-badge&logo=vault&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-222222?style=for-the-badge&logo=githubactions&logoColor=white)

#### Systems, Kernel & AI Inference
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Zig](https://img.shields.io/badge/Zig-F7A41D?style=for-the-badge&logo=zig&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Bash-11AB00?style=for-the-badge&logo=gnubash&logoColor=white)

#### Data & Messaging
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

---

### 📫 Contacts

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/npushkarev/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/zerozik)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/strudelll)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nikita79194106849@gmail.com)
