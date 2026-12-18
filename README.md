# Hi, I'm Nikita 👋

**DevOps / SRE & Local LLM Systems Engineer** — Linux internals, Kubernetes, C/C++, Zig, CUDA & Python. I work at the boundary between bare-metal infrastructure and low-level inference code, and contribute fixes upstream when tools break or leave performance on the table.

---

### 🔧 Open Source Contributions

**[ashhart/TensorFold](https://github.com/ashhart/TensorFold)** — native Zig/CUDA/Metal/Vulkan LLM inference engine (2.8k★, **contributor**)
- ✅ **merged** [#8461](https://github.com/ashhart/TensorFold/pull/8461) — `dsv41/tp(roce)`: sync ranks before boot collectives & propagate RoCE failures instead of fake `PoolExhausted` (confirmed on a 2nd 2× OEM DGX Spark pair, credited in release notes)
- ✅ **merged** [#8395](https://github.com/ashhart/TensorFold/pull/8395) — `tp(roce)`: `TF_TP_ROCE_CPU=auto` hybrid P-core selection (`cpu_capacity`) with zero-collision `TF_TP_PLAN_PIN` pairing on GB10 (credited in `CHANGELOG`)
- ✅ **merged** [#8410](https://github.com/ashhart/TensorFold/pull/8410) — `lanes(json_copy)`: strip consecutive tool line-number prefixes (`→`, `\t`, `: `, `|`) in lazy JSON shadow index for multi-line agent file edits (`3/3` PRs merged)

**[MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks)** — 2× NVIDIA DGX Spark TP2 RoCEv2 recipe (680★)
- ✅ **merged** [#172](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/172) — `systemd/supervise.sh`: boot-safe Docker + worker wait and live container adoption
- ✅ **shipped in `v1.4.1` (`patch 0083`)** [#200](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/200) — RoCE boot barrier & `Agreement` check fixing `#158` (live-verified on 2× DGX Spark)
- ✅ **shipped in `v1.4.3` (`patch 0095`)** [#236](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/236) — `Kernels`-owned per-stream `PfdFp8Scratch` fixing `0026` multi-stream CUDA race under `PF_TBO=1` (`103K` 3-needle verified)
- ✅ **shipped in `v1.4.3` (`local.sh.c1-example`)** [#171](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/171) — verified `C=1` + 4K prefill preset & GB10 P-core notes
- 🔄 **in review** [#257](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/257) — `patch 0111`: opt-in native `sm_89+`/`sm_121` FP8 `QMMA.16832` routed MoE EXL3 prefill (`PF_MOE_FP8=1`, all 7 half-bit widths `K2 ∈ {3..10}`, **`-25.0%` `gateup2`**, **`-45.5%` `rot`**, **`3,370–3,428 tok/s`** cold prefill, `100%` Intelligence Gate PASS)
- 📊 benchmarks [#170](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/issues/170) — full 2× DGX Spark `C=1` A/B knob matrix on `v1.4.2 + 595.112.07` (`3,182 tok/s` 50.5K prefill, `3,039 tok/s` 103K, `216.8 tok/s` copy-edit, `120.5 tok/s` code, `82.4 tok/s` RU prose, `71.6 tok/s` greedy)

**[conan-io/conan](https://github.com/conan-io/conan)** — C/C++ package manager (9.6k★)
- ✅ **merged** [#19965](https://github.com/conan-io/conan/pull/19965) — fix `cppstd_flag` for the `clang-cl` driver in C++23 / C++26 / `gnu++` modes
- 🔄 in review [#19963](https://github.com/conan-io/conan/pull/19963) — `conan.tools.gnu.is_mingw()` helper (+ [docs PR #4447](https://github.com/conan-io/docs/pull/4447))

**[ollama/ollama](https://github.com/ollama/ollama)** — local LLM runtime (190k★)
- 🔄 in review [#16661](https://github.com/ollama/ollama/pull/16661) — `mlxrunner`: validate affine quant params against packed tensor shapes
- 🔄 in review [#16663](https://github.com/ollama/ollama/pull/16663) — `convert`: read top-level text fields for text-only `gemma4` configs

**[Hugging Face (`zerozik`)](https://huggingface.co/zerozik)** — EXL3 `mul1` releases & 2× DGX Spark benchmarks
- 🚀 **model** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit) — ready-to-run 1M-context EXL3 `2.9bpw mul1` checkpoint (`0/300` hard refusals, `3,182 tok/s` 50.5K prefill, `120.5 tok/s` fresh code, `216.8 tok/s` copy-edit)
- 🧩 **overlay** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit) — `651 MB` drop-in EXL3 `5.0 bpw mul1` `L10–35 attn.wo_b` overlay + 1-cmd installer (`mean_roundtrip_nmse = 0.001152`; [Community PR #1](https://huggingface.co/drowzeys/keys-DeepSeekv4.1-1214-unleashed-diablo/discussions/1))
- 📊 **dataset** [`zerozik/dsv41-1214-dgx-spark-benchmarks`](https://huggingface.co/datasets/zerozik/dsv41-1214-dgx-spark-benchmarks) — reproducible 2× DGX Spark (`GB10`, `sm_121`) A/B speed + intelligence gate & 103K 3-needle dataset

---

### 🚀 Featured Repositories

| Project | Focus |
| --- | --- |
| [**dsv41-1214-dgx-spark-toolkit**](https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit) | 2× DGX Spark (`GB10`) `C=1` Turbo + 4K FP8 MoE prefill toolkit (`3,370–3,428 tok/s` cold prefill, `174.7–216.8 tok/s` copy-edit, `120.5 tok/s` code, `0/300` refusals EXL3 overlay, `patch 0111`, `+2.125 GiB` `kdump` RAM reclaim) |
| [**tensorfold-dsv41-gb10-patches**](https://github.com/npushkarev/tensorfold-dsv41-gb10-patches) | Archive of 55 custom Zig/CUDA TensorFold patches (`0069–0123`, `e19`) for 2× GB10 (`3,566 tok/s` FP8 MoE prefill) |
| [**ai395**](https://github.com/npushkarev/ai395) | AMD Ryzen AI Max+ 395 (`Strix Halo`) local LLM stack: `llama.cpp` Vulkan, ROCm, Ollama |
| [**icebook7-linux-fan**](https://github.com/npushkarev/icebook7-linux-fan) | Linux EC diagnostics & quiet fan control on Ryzen laptops |
| [**obsidian-trello-kanban**](https://github.com/npushkarev/obsidian-trello-kanban) | Air-gapped offline Kanban plugin + installer for Obsidian |
| [**BAUM-STORAGE-HACKATON**](https://github.com/npushkarev/BAUM-STORAGE-HACKATON) | 🥇 1st place — Baum Storage × F+ Tech Hackathon |

---

### 🧠 About Me

- DevOps / SRE & systems engineer with a **strong background in C/C++, Zig, CUDA and Python**
- Deep understanding of **Linux internals, RDMA/RoCEv2 networking, scheduling, processes and memory**
- Operate a **2× NVIDIA DGX Spark (`GB10`, dual-rail 200GbE ConnectX-7 RoCEv2)** local inference cluster (1M context, EXL3 `mul1`) + **Proxmox / Kubernetes homelab** managed via **Terraform + Ansible**
- Build **offline-first AI infrastructure**: local multi-node LLM serving, EXL3 quantization, WhisperX/pyannote pipelines, RAG on Qdrant
- Prefer **measured benchmarks, automation and observability over magic**

---

### 🧩 Core Skills

#### Systems & AI Inference
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=C%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![Zig](https://img.shields.io/badge/Zig-F7A41D?style=for-the-badge&logo=zig&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-%2311AB00.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0078d7.svg?style=for-the-badge&logo=postgresql&logoColor=white)

#### DevOps / SRE & Infrastructure
![Linux](https://img.shields.io/badge/Linux-36A215.svg?style=for-the-badge&logo=linux&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0078d7.svg?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-222222?style=for-the-badge&logo=githubactions&logoColor=white)

#### Databases & Data
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0078d7.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)

---

### 🧠 Problem Solving

<p align="center">
  <img src="https://leetcard.jacoblin.cool/HYUEHFJKhfjklkej?theme=dark&font=Roboto&ext=heatmap" alt="LeetCode stats">
</p>

🔗 [LeetCode profile](https://leetcode.com/HYUEHFJKhfjklkej/)

---

### 📫 Contacts

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/npushkarev/)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/strudelll)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/zerozik)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nikita79194106849@gmail.com)
