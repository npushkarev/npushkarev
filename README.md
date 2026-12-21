# Hi, I'm Nikita 👋

**DevOps / SRE & Local LLM Systems Engineer** — Linux internals, Kubernetes, C/C++, Zig, CUDA & Python. I work at the boundary between bare-metal infrastructure and low-level inference code, and contribute fixes upstream when tools break or leave performance on the table.

---

### ⚡ 2× NVIDIA DGX Spark (`GB10`, `sm_121`) Speed Benchmarks — `DeepSeek-V4.1-Flash-1214`

<p align="center">
  <img src="https://img.shields.io/badge/50.5K%20Cold%20Prefill-3%2C727%20tok%2Fs%20(%2B25%25)-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="50.5K Prefill">
  <img src="https://img.shields.io/badge/119K%20Cold%20(3--Needle)-3%2C352%20tok%2Fs%20(3%2F3)-76B900?style=flat-square" alt="119K Prefill">
  <img src="https://img.shields.io/badge/T%3D1%20High--Think%20Prose-62.7%E2%80%9367.2%20tok%2Fs-A78BFA?style=flat-square" alt="T=1 Prose">
  <img src="https://img.shields.io/badge/Code%20Edit-193.9%E2%80%93215.4%20tok%2Fs-38BDF8?style=flat-square" alt="Code Edit">
  <img src="https://img.shields.io/badge/Active%20GPU%20RAM--314%20MB%20Saved-F59E0B?style=flat-square" alt="RAM Saved">
  <img src="https://img.shields.io/badge/Intelligence%20Gate-100%25%20PASS-22C55E?style=flat-square" alt="Quality Gate">
</p>

<p align="center">
  <a href="https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit">
    <img src="assets/gb10_speed_dashboard.svg" alt="DeepSeek-V4.1-Flash-1214 on 2x NVIDIA DGX Spark GB10 Speed Dashboard" width="100%">
  </a>
</p>

| Category | Workload (`C=1`, `1M ctx`, `VISION=1`, `EXPERT_TOPP=0.85`) | Baseline | **`v1.5.2 + 0119–0122`** | Delta / Verification |
|---|---|---:|---:|---|
| 🚀 **Prefill** | **`50.5K` cold prefill** (`50,492 tok`) | `2,980.3 tok/s` | **`3,714.8–3,726.7 tok/s`** (`13.55–13.59 s`) | **`+24.6–25.0%`** · warm **`0.34–0.36 s`** |
| 🚀 **Prefill** | **`58.6K` / `119.1K` cold 3-needle** | `~2,980` / `3,039` | **`3,544.7` / `3,352.2 tok/s`** | **3/3 PASS** · warm `0.609 / 0.690 s` |
| ✍️ **Prose** | **Controlled `T=1.0` `thinking=high`** (`5×768`) | `59.49 tok/s` | **`62.71 tok/s`** (peak **`67.15`**) | **`+5.4%`** · `-8.5%` ms/round |
| ✍️ **Prose** | **Greedy prose (`T=0.0`, 512 tok)** | `71.40` / `78.57` | **`72.00` / `82.64 tok/s`** | **`+5.2%`** · `dup8 = 0.0` |
| 💻 **Code** | **Fresh code / Executable Python** | `120.5` / `124.6` | **`118.1` / `127.7 tok/s`** | **PASS** (compiled & ran tests) |
| 💻 **Code** | **History edit / OpenAI `prediction` edit** | `189.5` / `209.8` | **`193.9` / `215.4 tok/s`** | **All-time records** (`+2.3–2.7%`) |
| 🧠 **Memory** | **`v1.5.2` Reclaim + FP8 Engram + `2×1M` Pool** | `4.9/4.2 GiB` (`419s` boot) | **`10.6/9.2 GiB` boot · `7.5/6.4 GiB` load** | **`303.6 s` boot (`-28%`)** · `2M` Engram · `0` graph evicts |
| ✅ **Gate** | **Full Intelligence Gate (`quality_gate_1214`)** | 100% PASS | **100% PASS** | `5/5` math · `32K` `7.61s` · `toolcheck` · `anthropiccheck` |

*Full raw JSONL dataset: [`zerozik/dsv41-1214-dgx-spark-benchmarks`](https://huggingface.co/datasets/zerozik/dsv41-1214-dgx-spark-benchmarks) · Reproducible toolkit & patches: [`dsv41-1214-dgx-spark-toolkit`](https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit).*

---

### 🔧 Open Source Contributions

**[ashhart/TensorFold](https://github.com/ashhart/TensorFold)** — native Zig/CUDA/Metal/Vulkan LLM inference engine (2.8k★, **contributor — 7 merged PRs**)
- ✅ **merged** [#10373](https://github.com/ashhart/TensorFold/pull/10373) (via [#10443](https://github.com/ashhart/TensorFold/pull/10443)) — `dsv41-cuda`: opt-in native CUDA Engram `_fuse_dec` epilogue (`0` BF16 bit diffs on `sm_121a`, `5.8×–7.6×` faster than Triton, `361/361` device-host tests)
- ✅ **merged** [#10346](https://github.com/ashhart/TensorFold/pull/10346) (via [#10446](https://github.com/ashhart/TensorFold/pull/10446)) — `server(dsml)`: recover valid `<invoke>` tool calls after self-aborted orphan parameter openers
- ✅ **merged** [#10347](https://github.com/ashhart/TensorFold/pull/10347) (via [#10435](https://github.com/ashhart/TensorFold/pull/10435)) — `exl3(x3seg)`: 100% bit-exact branchless `bf16_sq_f64` (`0/65,536` mismatches, `0/12` GB10 token diffs) & direct segment indexing (`1.78×–2.10×`, `39` regs)
- ✅ **merged** [#10348](https://github.com/ashhart/TensorFold/pull/10348) (via [#10437](https://github.com/ashhart/TensorFold/pull/10437)) — `dsv41(router_glue)`: pair gate/up rotations per warp in `router_group_rot` (`-50%` CTAs, `1.16×–1.20×`, `0` bit diffs)
- ✅ **merged** [#8461](https://github.com/ashhart/TensorFold/pull/8461) — `dsv41/tp(roce)`: sync ranks before boot collectives & propagate RoCE failures instead of fake `PoolExhausted` (confirmed on a 2nd 2× OEM DGX Spark pair, credited in release notes)
- ✅ **merged** [#8395](https://github.com/ashhart/TensorFold/pull/8395) — `tp(roce)`: `TF_TP_ROCE_CPU=auto` hybrid P-core selection (`cpu_capacity`) with zero-collision `TF_TP_PLAN_PIN` pairing on GB10 (credited in `CHANGELOG`)
- ✅ **merged** [#8410](https://github.com/ashhart/TensorFold/pull/8410) — `lanes(json_copy)`: strip consecutive tool line-number prefixes (`→`, `\t`, `: `, `|`) in lazy JSON shadow index for multi-line agent file edits
- 🔄 **in review** [#10374](https://github.com/ashhart/TensorFold/pull/10374) — `dsv41-cuda`: opt-in FP8 E4M3 Engram `wkv` quantization & CUDA decode/`QMMA.16832` kernels (`-50%` VRAM vs BF16, `2.0×` decode @ `243 GB/s`)

**[MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks)** — 2× NVIDIA DGX Spark TP2 RoCEv2 recipe (680★)
- ✅ **merged** [#172](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/172) — `systemd/supervise.sh`: boot-safe Docker + worker wait and live container adoption
- ✅ **shipped in `v1.4.1` (`patch 0083`)** [#200](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/200) — RoCE boot barrier & `Agreement` check fixing `#158` (live-verified on 2× DGX Spark)
- ✅ **shipped in `v1.4.3` (`patch 0095`)** [#236](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/236) — `Kernels`-owned per-stream `PfdFp8Scratch` fixing `0026` multi-stream CUDA race under `PF_TBO=1` (`103K` 3-needle verified)
- ✅ **shipped in `v1.4.3` (`local.sh.c1-example`)** [#171](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/171) — verified `C=1` + 4K prefill preset & GB10 P-core notes
- 🔄 **in review** [#257](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/257) — `patches 0119–0120`: opt-in FP8 `QMMA.16832` routed MoE EXL3 prefill (`+11.7%` isolated) + BF16 `down2` + TC router + persistent 4K ws (**`3,706–3,727 tok/s`** 50.5K / **`3,352 tok/s`** 119K cold prefill, `v1.5.2`-clean, `127/127` tests)
- 🔄 **in review** [#262](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/262) — `patch 0121`: 100% bit-exact `C=1` decode turbo (`router_gemv` `1.6–1.9×`, `x3ld_epi.down PD=2`, graphed `top_k` Markov, DSML orphan recovery merged onto `0116`, `v1.5.2`-clean)
- 🔄 **in review** [#263](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/pull/263) — `patch 0122`: bit-exact native CUDA `fuse_dec` (`5.8–7.6×`), `x3seg.rot_in` (`2.1×`), paired `router_group_rot` (all merged upstream in TensorFold) + opt-in FP8 E4M3 Engram `W_K`/`W_V` (`ENGRAM_WKV_FP8=1`, default `0`, `-157.2 MB/rank`, `2.0×` decode @ `243 GB/s`)
- 📊 benchmarks [#170](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks/issues/170) — full 2× DGX Spark `C=1` A/B knob matrix on `v1.4.2–v1.4.5 + 595.112.07`

**[conan-io/conan](https://github.com/conan-io/conan)** — C/C++ package manager (9.6k★)
- ✅ **merged** [#19965](https://github.com/conan-io/conan/pull/19965) — fix `cppstd_flag` for the `clang-cl` driver in C++23 / C++26 / `gnu++` modes
- 🔄 in review [#19963](https://github.com/conan-io/conan/pull/19963) — `conan.tools.gnu.is_mingw()` helper (+ [docs PR #4447](https://github.com/conan-io/docs/pull/4447))

**[ollama/ollama](https://github.com/ollama/ollama)** — local LLM runtime (190k★)
- 🔄 in review [#16661](https://github.com/ollama/ollama/pull/16661) — `mlxrunner`: validate affine quant params against packed tensor shapes
- 🔄 in review [#16663](https://github.com/ollama/ollama/pull/16663) — `convert`: read top-level text fields for text-only `gemma4` configs

**[Hugging Face (`zerozik`)](https://huggingface.co/zerozik)** — EXL3 `mul1` releases & 2× DGX Spark (`GB10`) benchmarks
- 🚀 **model** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw-Ablit) — ready-to-run 1M-context EXL3 `2.9bpw mul1` checkpoint (`0/300` hard refusals, `3,727 tok/s` 50.5K / `3,352 tok/s` 122.4K cold prefill, `62.7–67.2 tok/s` `T=1` high-think prose, `193.9–215.4 tok/s` code edit)
- 🧩 **overlay** [`zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit`](https://huggingface.co/zerozik/DeepSeek-V4.1-Flash-1214-EXL3-mul1-wo_b-drowzeys-ablit) — `651 MB` drop-in EXL3 `5.0 bpw mul1` `L10–35 attn.wo_b` overlay + 1-cmd installer (`mean_roundtrip_nmse = 0.001152`; [Community PR #1](https://huggingface.co/drowzeys/keys-DeepSeekv4.1-1214-unleashed-diablo/discussions/1))
- 📊 **dataset** [`zerozik/dsv41-1214-dgx-spark-benchmarks`](https://huggingface.co/datasets/zerozik/dsv41-1214-dgx-spark-benchmarks) — reproducible 2× DGX Spark (`GB10`, `sm_121`) A/B speed & intelligence runs (`19` runs), `60K–122K` 3-needle, controlled `T=1` high-think prose & `15` GB10 CUDA kernel microbenchmarks

---

### 🚀 Featured Repositories

| Project | Focus |
| --- | --- |
| [**dsv41-1214-dgx-spark-toolkit**](https://github.com/npushkarev/dsv41-1214-dgx-spark-toolkit) | 2× DGX Spark (`GB10`) `C=1` Turbo + FP8 MoE/Engram stack (`patches 0111–0114`, **`3,727 tok/s`** 50K / **`3,352 tok/s`** 122K cold prefill, **`62.7–67.2 tok/s`** `T=1` high-think prose, **`193.9–215.4 tok/s`** code edit, **`-314 MB`** GPU RAM, `0/300` refusals EXL3 overlay, `+2.125 GiB` `kdump` RAM reclaim) |
| [**titan2-linux**](https://github.com/npushkarev/titan2-linux) | Native Linux 7.2 (Ubuntu 24.04 ARM64) on Unihertz Titan 2 (`MT6878`): Mali-G615 Panthor GPU, dual displays, 33 checkpatch-strict kernel drivers & 9 mainline patch series |
| [**tensorfold-dsv41-gb10-patches**](https://github.com/npushkarev/tensorfold-dsv41-gb10-patches) | Archive of 55 custom Zig/CUDA TensorFold patches (`0069–0123`, `e19`) for 2× GB10 (`3,566 tok/s` FP8 MoE prefill) |
| [**ai395**](https://github.com/npushkarev/ai395) | AMD Ryzen AI Max+ 395 (`Strix Halo`) local LLM stack: `llama.cpp` Vulkan, ROCm, Ollama |
| [**icebook7-linux-fan**](https://github.com/npushkarev/icebook7-linux-fan) | Linux EC diagnostics & quiet fan control on Ryzen laptops |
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
