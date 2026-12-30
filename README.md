# Bilwasiva Basu Mallick

**Principal Applied AI Scientist · ML Systems Architect · 5-Language Polyglot Open-Source Creator (Python · Rust · C++20 · Go · TypeScript) · Engineering Leader · 2× NeurIPS 2026 Sole Author**

[![Live Portfolio](https://img.shields.io/badge/Portfolio-bilwasiva.github.io-0d6f6a?style=flat-square)](https://bilwasiva.github.io/)
[![Open-Source Hub](https://img.shields.io/badge/Open_Source-12_Zero--Dep_Libraries_(5_Langs)-0b827c?style=flat-square)](https://bilwasiva.github.io/opensource/)
[![93+ AI Systems](https://img.shields.io/badge/Systems_Catalog-93+_Systems_Across_44_Sectors-2449d9?style=flat-square)](https://bilwasiva.github.io/projects/)
[![8-Track Role Dossier](https://img.shields.io/badge/Leadership-8--Track_Role_Dossier-102446?style=flat-square)](https://bilwasiva.github.io/leadership/)
[![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-2×_Sole_Author-172c57?style=flat-square)](https://bilwasiva.github.io/research/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-bilwasiva-0a66c2?style=flat-square)](https://www.linkedin.com/in/bilwasiva/)
[![Résumé PDF](https://img.shields.io/badge/Résumé-PDF_Download-3559ef?style=flat-square)](https://drive.google.com/file/d/1gPxknuBRddlNLy1l4IB9EwX9YlxjICuM/view?usp=sharing)

**10.5+ years** turning frontier ML research into **41+ production & research AI systems**, **12 zero-dependency polyglot open-source libraries (8 Python 3.10–3.13 · 1 Pure Rust 2021 · 1 Modern C++20 · 1 Pure Go 1.22+ · 1 TypeScript / Node 22)**, **35 company-scale & frontier blueprints across 44 sectors**, and **0-to-1 ML organizations** across **KLA, Amazon (Principal Applied Scientist), Oracle, Rakuten R&D, Cisco & Microsoft Research**.  
**BITS Pilani** M.E. & B.E. Computer Science (**CS Dept. Rank 1, CGPA 9.3/10**) · **The Ohio State University Fisher College of Business** STEM MBA in Tech/AI Strategy & Finance (**GPA 3.9/4.0**, graduating April 2027) · **US Work Authorized (No Sponsorship Required)**.

---

### 5-Language Polyglot Open-Source Ecosystem — 12 Zero-Dependency Libraries ([Explore Interactive Hub →](https://bilwasiva.github.io/opensource/))

> Every library below has **zero third-party runtime dependencies** (pure Python stdlib, Pure Rust `std` with 0 crates, Modern C++20 STL, Pure Go stdlib with 0 external modules, or Node 22 native TypeScript with 0 npm packages), ships with an installable CLI / binary, `ARCHITECTURE.md`, `CITATION.cff`, MIT license, executed reproducible benchmarks, semantic GitHub Releases, and **100% green GitHub Actions CI**.

| Library | Lang | Version & CI | Domain | Verified Executed Benchmark | Install / Build |
| :--- | :---: | :--- | :--- | :--- | :--- |
| [**`numberbank`**](https://github.com/Bilwasiva/numberbank) | Python | `v4.0.0` [![CI](https://github.com/Bilwasiva/numberbank/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/numberbank/actions/workflows/ci.yml) | Scientific Integrity Compiler (`arXiv:2612.08443`) | **100.0% F1-Integrity** (`630/630` across 42 faults, `0.0%` FAR, `p = 4.85e-41`), 33 CLI cmds, [7-Tab Live Workbench](https://bilwasiva.github.io/numberbank/) | `pip install git+https://github.com/Bilwasiva/numberbank.git` |
| [**`kvrouter-go`**](https://github.com/Bilwasiva/kvrouter-go) | **Go** | `v1.0.0` [![CI](https://github.com/Bilwasiva/kvrouter-go/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/kvrouter-go/actions/workflows/ci.yml) | Prefix-Aware KV-Cache Router & DRR Fairness | **`91.19%` cache hit (`+30.8 pp` vs RR)**, **`−77.6%` Mean TTFT**, **`12.11 ms` disagg P99 TPOT** (`100%` goodput), **`3.2×` DRR Jain fairness**, **`823.9K ops/s`** (`-race` clean) | `go install github.com/Bilwasiva/kvrouter-go/cmd/kvrouter@v1.0.0` |
| [**`mcp-shield-ts`**](https://github.com/Bilwasiva/mcp-shield-ts) | **TypeScript** | `v1.0.0` [![CI](https://github.com/Bilwasiva/mcp-shield-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/mcp-shield-ts/actions/workflows/ci.yml) | MCP Security Firewall & Rug-Pull Pinning | **`12/12` (`100%`) red-team blocked** (poisoning, Unicode Tag/BiDi, rug-pull, shadowing, SSRF, exfil), **`0/12` (`0.00%`) false blocks**, **`62.3K calls/s`** (`15.4 µs` mean) | `npm test && npm run bench` *(Node 22 native TS, 0 npm deps)* |
| [**`graphrbac`**](https://github.com/Bilwasiva/graphrbac) | **Rust** | `v1.0.0` [![CI](https://github.com/Bilwasiva/graphrbac/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/graphrbac/actions/workflows/ci.yml) | O(1) Bitmap RBAC & Zero-Trust GraphRAG | **`2.52 ns/op`** (`397.0 M checks/sec`), 5-hop GraphRAG `2,902→17` (**`−99.41%` blast radius**, `0` leaks, `10.8 µs`), Top-10 vector pre-filter **`100.0%` vs `0.0%` recall** | `cargo install --git https://github.com/Bilwasiva/graphrbac` |
| [**`tickcore-sim`**](https://github.com/Bilwasiva/tickcore-sim) | **C++20** | `v1.0.0` [![CI](https://github.com/Bilwasiva/tickcore-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/tickcore-sim/actions/workflows/ci.yml) | Lock-Free L2 Order Book, SPSC & Purged CV | Wait-free SPSC **`54.74 M msg/sec`** (`18.27 ns/msg`); Flat L2 LOB `49.43 M ticks/sec` (**`P50 41 ns · P99 125 ns · P99.9 305 ns`**); Purged CV `+0.9593 → −0.0239`; DSR `0.0000` | `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build` |
| [**`quantkernel-lab`**](https://github.com/Bilwasiva/quantkernel-lab) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/quantkernel-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/quantkernel-lab/actions/workflows/ci.yml) | FP8/NVFP4/MXFP4, Hadamard & SmoothQuant | **Hadamard `3.02×` crest tightening** (kurtosis `42.8→−1.0`, `1.78e-15` err); **NVFP4-16 `+8.28 dB`** over naive W4A4 (`16.74` vs `8.46 dB`); **FP8 E4M3 `+6.16 dB`** vs E5M2 | `pip install git+https://github.com/Bilwasiva/quantkernel-lab.git` |
| [**`decontam-bench`**](https://github.com/Bilwasiva/decontam-bench) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/decontam-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/decontam-bench/actions/workflows/ci.yml) | LLM Contamination, AST Clones & Min-K% | **`1.0000` Precision · `1.0000` Recall · `1.0000` F1 · `0.0000` Clean FPR** (verbatim + 32×4 LSH paraphrase + renamed Python AST); **Min-K% AUC `1.0000`**; Exchangeability `p = 0.0050` | `pip install git+https://github.com/Bilwasiva/decontam-bench.git` |
| [**`grpo-verifylab`**](https://github.com/Bilwasiva/grpo-verifylab) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/grpo-verifylab/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/grpo-verifylab/actions/workflows/ci.yml) | Post-Training Dr. GRPO, Staleness & DevAI | Vanilla GRPO **`0.1250×`** penalty shrink vs **Dr. GRPO `1.0000×`**; Async SGLang→FSDP2 max safe lag **`= 4`**; Goodhart gap **`−0.3655`**; Critical Periods `k* = 3` (`0.0` drift) | `pip install git+https://github.com/Bilwasiva/grpo-verifylab.git` |
| [**`judgecalib`**](https://github.com/Bilwasiva/judgecalib) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/judgecalib/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/judgecalib/actions/workflows/ci.yml) | LLM-as-a-Judge Calibration & Drift CI | **−65.74% ECE** (`0.1987→0.0681` Armijo Platt), `90.0%` conformal coverage, exact BT order under `+0.25` slot bias, PSI/KS drift gate | `pip install git+https://github.com/Bilwasiva/judgecalib.git` |
| [**`verifymesh`**](https://github.com/Bilwasiva/verifymesh) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/verifymesh/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/verifymesh/actions/workflows/ci.yml) | Agent Tool Contracts, Taint & Sagas | **10/10 attacks blocked (`100%`)**, `0.00%` false blocks (`5/5` legit + reverse rollback), **`0.0613 ms`** mean gate, SHA-256 audit chain | `pip install git+https://github.com/Bilwasiva/verifymesh.git` |
| [**`causaleval`**](https://github.com/Bilwasiva/causaleval) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/causaleval/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/causaleval/actions/workflows/ci.yml) | Experimentation, CUPED/CUPAC, mSPRT & OPE | **−86.26% var** (`7.28×` traffic via cross-fitted CUPAC), **`0.33%`** mSPRT vs `15.67%` peeking FPR, Doubly Robust OPE `0.3624` covering `0.3410` truth | `pip install git+https://github.com/Bilwasiva/causaleval.git` |
| [**`roofline-llm`**](https://github.com/Bilwasiva/roofline-llm) | Python | `v1.0.0` [![CI](https://github.com/Bilwasiva/roofline-llm/actions/workflows/ci.yml/badge.svg)](https://github.com/Bilwasiva/roofline-llm/actions/workflows/ci.yml) | GPU Roofline, MLA KV-Cache & Disaggregation | **EAGLE `2.817×`** at `B=1` (crossover **`B* = 345`**), **DeepSeek-V3 MLA `7.34×`** smaller KV, **`9P:4D` disagg `−23.53%` GPUs** (`34→26 H100s`) | `pip install git+https://github.com/Bilwasiva/roofline-llm.git` |

---

### Executive, Research & Engineering Scoreboard (10.5+ Years)

| Dimension | Verified Track Record |
| :--- | :--- |
| **Peer-Reviewed Research** | **2× Sole-Authored NeurIPS 2026 Workshop Papers** (Atlanta: *AI-Native Academia* `arXiv:2612.08443v1` & *DevAI: Measured Critical Periods*) |
| **5-Language Open Source** | **12 Zero-Dependency Libraries (Python · Rust · C++20 · Go · TypeScript)** + **5 Public Simulators/Repos** (`17` public OSS systems total) — 100% green GitHub Actions CI across Linux/macOS |
| **Production AI Systems** | **41+ documented systems** across Post-Training RL (GRPO/RLVR/DPO), FP8/NVFP4/W4A8 + EAGLE Quantization (`3.1×` decode, `−58%` cost), C++20 Quant (`−68%` P99), RecSys (`70M–250M` users), Multimodal/Video & 3D Physical AI |
| **Multi-Agent Governance** | **AURORA** (KLA): 10-agent LangGraph + MCP harness delivering `1,000+` verified PRs across 19 repos, 11 domain gates, **29 Claude Code skills**, and O(1) bitmap Neo4j RBAC (`1.5M+` nodes, 51 DBs, `−92%` blast radius) |
| **Organizational Leadership** | Founded 0-to-1 **16-member** ML org at Oracle (`$9M → $20M ARR`, 4-qtr Multimodal LLM roadmap `25%` early, release cycle `16 → 7 wks`, 42 clients); directed **15-member** org & **mentored 51+ engineers across 7 teams** at Amazon (`45` business cases, `12` VP launches, `$28M+` Kindle lift, `−93%` compute cost) |
| **Company-Scale Blueprints** | [**35 End-to-End Reference Architectures**](https://bilwasiva.github.io/projects/?category=blueprint) spanning Sectors 10–44 (KVRouter-Mesh, MCP-Shield Proxy, QuantForge-FP4, WorldSim-Fleet, VoiceStream-Duplex, AutoKernel-Evolve, PD-Mesh, ChronosFS, Firecracker/Temporal Sandboxes, 1,000-GPU HyperSched, SR 11-7 MRM, ContextOS & OmniSearch) |

---

### Additional Public Repositories & Reproducible Essay Simulators

- **[`Bilwasiva/bilwasiva.github.io`](https://github.com/Bilwasiva/bilwasiva.github.io)** — Full portfolio with global `⌘K` Command Palette, **[5-Language Open-Source Hub](https://bilwasiva.github.io/opensource/)**, interactive **[93+ Systems Explorer & Side-by-Side Comparison Matrix (44 Sectors)](https://bilwasiva.github.io/projects/)**, **[Interactive 8-Track Role-Fit Dossier + Print-Ready PDF](https://bilwasiva.github.io/leadership/)**, **[NeurIPS 2026 Research Hub](https://bilwasiva.github.io/research/)**, and 29 systems-level essays with unit-tested simulators (`examples/`)
- **[`Bilwasiva/Shared-Nearest-Neighbours-Based-DBSCAN`](https://github.com/Bilwasiva/Shared-Nearest-Neighbours-Based-DBSCAN)** — Variable-density manifold clustering via shared k-NN overlap graphs
- **[`@bilwa496`](https://github.com/bilwa496)** — Additional applied ML & algorithms repositories

---

### Selected Technical Deep Dives ([Read All 29 Essays →](https://bilwasiva.github.io/writing/))

- **[The Personalization Engine: Modern Recommender Systems](https://bilwasiva.github.io/2026-11-29-the-personalization-engine-modern-recommender-systems/)** *(with IPS counterfactual simulator)*
- **[From Pixels to Policies: World Models, VLA & Physical AI](https://bilwasiva.github.io/2026-11-27-from-pixels-to-policies-world-models-physical-ai/)** *(with safety-shielded MPC simulator)*
- **[Can AI Really Forget? Machine Unlearning](https://bilwasiva.github.io/2026-11-27-can-ai-really-forget-machine-unlearning/)** *(with exact Woodbury rank-k deletion code)*
- **[The Economics of Thinking: Reasoning Models & Test-Time Compute](https://bilwasiva.github.io/2026-11-25-the-economics-of-thinking/)** *(with imperfect verifier simulator)*
- **[The Agent Is Not the Architecture: Engineering Reliable AI Agents](https://bilwasiva.github.io/2026-11-21-the-agent-is-not-the-architecture/)**
- **[Inside the LLM Inference Engine](https://bilwasiva.github.io/2026-11-20-inside-the-llm-inference-engine/)**

---

### Direct Contact & All 12 Verified Profiles

> **US Work Authorized (No Sponsorship Required)** · Open to **VP / Director / Head of AI**, **Principal / Staff Research Scientist**, **ML Infra & GPU Architect**, **Agentic AI / MRM Risk Lead**, **Robotics VLA**, **Quant Researcher**, and **University Seminar / Podcast** invitations (US Nationwide, Remote, or India).

- **US Direct Mobile / SMS:** `+1 (614) 405-1679`
- **India Mobile / WhatsApp:** `+91 7980893569` ([WhatsApp](https://wa.me/917980893569))
- **Emails:** [`bilwa496.senior.ml.scientist@gmail.com`](mailto:bilwa496.senior.ml.scientist@gmail.com) *(Recruiting & ML Leadership)* · [`basumallick.2@osu.edu`](mailto:basumallick.2@osu.edu) *(Academic & Research)* · [`tintinmyself@gmail.com`](mailto:tintinmyself@gmail.com) *(Direct)*
- **All Profiles:** [Portfolio](https://bilwasiva.github.io/) · [Open-Source Hub](https://bilwasiva.github.io/opensource/) · [93+ Systems](https://bilwasiva.github.io/projects/) · [8-Track Leadership Dossier](https://bilwasiva.github.io/leadership/) · [NeurIPS Research](https://bilwasiva.github.io/research/) · [Contact Hub](https://bilwasiva.github.io/contact/) · [LinkedIn](https://www.linkedin.com/in/bilwasiva/) · [Executive MBA Portfolio](https://bilwasiva-leadership-mba.pages.dev/) · [arXiv](https://arxiv.org/abs/2612.08443) · [X / Twitter](https://x.com/bilwasiva) · [YouTube](https://www.youtube.com/c/BilwasivaBasuMallick) · [Medium](https://medium.com/@f2015020) · [WordPress](https://bilwasiva.wordpress.com/) · [Résumé PDF](https://drive.google.com/file/d/1gPxknuBRddlNLy1l4IB9EwX9YlxjICuM/view?usp=sharing)