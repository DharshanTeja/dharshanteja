<div align="center">

  # ⚡ Dharsan Theja (Dharshan)
  
  ### 🧠 **Full Stack AI Developer • Systems Architect • Founder @ Pragna Setu**
  
  [![Website](https://img.shields.io/badge/Live_Portfolio-06B6D4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://github.com/DharshanTeja/Portfolio)
  [![Pragna Setu](https://img.shields.io/badge/Pragna_Setu-10B981?style=for-the-badge&logo=airplayvideo&logoColor=white)](https://pragnasetu.in/)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dharshan-teja-6493b4255/)
  [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dharshantejamsk@gmail.com)
  [![Location](https://img.shields.io/badge/Location-Bangalore%2C%20IN-7928CA?style=for-the-badge&logo=google-maps&logoColor=white)](#)

  <br />

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2800&pause=1000&color=06B6D4&center=true&vCenter=true&width=600&lines=Full+Stack+AI+Developer;Founder+%40+Pragna+Setu;Creator+of+Pragna+Forge+%26+Relay;Zero-Trust+Systems+Architect" alt="Typing SVG" />

</div>

---

### 🔮 The Engineering Vision

> *"Modern AI should not just dump pre-packaged answers—it should cultivate first-principles reasoning. True full-stack AI engineering requires mastering every link in the chain: from high-DPI reactive streaming frontends, through low-latency inference orchestration, down to bare-metal Linux server concurrency and kernel-isolated execution sandboxes."*

I am a **Full Stack AI Developer** and **Systems Architect** based in **Bangalore, India**. I specialize in bridging **cutting-edge GenAI & LLM Orchestration** with **high-performance distributed systems, sandboxed execution runtimes, and zero-trust backend architectures**:

- 🚀 **Founder & Lead Architect** at **[Pragna Setu](https://pragnasetu.in/)**: Engineered a production first-principles Socratic educational ecosystem powered by three domain-isolated pedagogical tutors (**Acharya** for *Science & foundational concepts*, **Manthan** for *Mathematics, numerical physics & step-by-step logic*, and **Yantra** for *Computing & core engineering subjects*), achieving **94.2%** direct-answer leakage mitigation with an enforced 4-attempt ceiling and **< 240ms TTFT**.
- ⚡ **Creator of [Pragna Forge](https://pragnasetu.in/)**: Architected a 100% isolated, fail-closed remote code execution engine compiling and executing untrusted student code in **C, C++, Java, Python, and JavaScript** inside hardened Docker container sandboxes (`--network none`, `--read-only`, `cap-drop=ALL`, `UID 10001`, 64 PIDs, 256MB RAM + 0 swap) with sub-25ms native execution and Piston v2 compatibility.
- 📮 **Architect of [Pragna Relay (Pragna Post)](https://pragnasetu.in/)**: Built a dedicated, self-hosted outbound mail engine with cryptographic DKIM (RSA-2048), SPF/DMARC alignment, automated VERP bounce classification, a two-stream reputation firewall (Transactional vs. Guardian Reports), zero subject/body disk logging, and strict fail-closed HTTP 409 suppression handling.
- 💡 **Creator of Divā (दिवा)**: Engineered a high-speed API-routed conversational AI concierge bridging `pragnasetu.in` and `dharshan.pragnasetu.in` with isolated ChromaDB vector grounding (**24/24** top-hit retrieval accuracy), deterministic URL injection (**0/8** fabricated links), SSE streaming, and a 4-tier edge security gate.
- 🎮 **Principal Architecture Designer** on **[RoyalRP](https://github.com/DharshanTeja/royalrp)**: Designed a four-tier Zero-Trust FiveM framework (`330+` authenticated FastAPI endpoints, `20` native RoyalOS apps across 4 handset tiers & 2 SIM networks, `u2netp` ONNX garment matting with sky-halo decontamination, and SQLite WAL + async MySQL mirror persistence).
- 💼 **Software Engineer** at **[Harey Bharath Services](https://hareybharath.com)**: Delivering scalable full-stack applications, recruitment pipelines, and modernizing enterprise platforms into component-driven React & TypeScript environments.
- 🔬 **Published Whitepaper Author**: Authored technical whitepapers on *Socratic AI Restraint Architectures (V1.17.0)* and *Zero-Trust Micro-Economic Engines for GTA V Roleplay Servers (Series 2026.1)*.

---

### 📐 Full-Stack AI System Architecture Blueprint

```text
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                     PRAGNA SETU ECOSYSTEM TOPOLOGY                                     │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘

 [ pragnasetu.in ]            [ app.pragnasetu.in ]          [ admin.pragnasetu.in ]   [ dharshan.pragnasetu.in ]
 (Static Marketing)            (Student Workspace)              (Admin Console)           (Founder Portfolio)
  • GSAP Shaded Tutor Orb       • 3 Socratic Tutors (Chat)       • Curriculum Authoring    • React 19 Portfolio
  • Public Subjects & Blog      • Guided Chapter Runs & Quiz     • Token Metrics & Boosts  • Interactive Divā
  • Divā Concierge (/ask)       • Practice Lab & Code IDE        • Chroma Vector Store       Concierge Widget
                                • Notes, PDF Export & Devices    • Audit Trail & Review
         │                              │                               │                       │
         └──────────────────────────────┼───────────────────────────────┴───────────────────────┘
                                        ▼ (HTTPS / SSE / CORS / Cloudflare Turnstile)
 ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │                                EDGE & GATEWAY INFRASTRUCTURE PERIMETER                                │
 │ • Cloudflare Edge TLS 1.3 & Origin mTLS • Nginx Reverse Proxy (limit_req Flood Shedding)              │
 │ • Zero-Trust RBAC: 155+ Permission-Gated /api/v1 Routes across 29 PostgreSQL Tables (Alembic ORM)     │
 │ • 4-Vector Prompt Guard + Network-Synced IST Clock (clock.py) + Per-Device JWT jti Revocation         │
 └──────────────────────────────────────────────────┬────────────────────────────────────────────────────┘
                                                    │
                 ┌──────────────────────────────────┴──────────────────────────────────┐
                 ▼                                                                     ▼
 ┌──────────────────────────────────────────────┐                    ┌───────────────────────────────────┐
 │       COGNITIVE SOCRATIC ORCHESTRATION       │                    │     PRAGNA FORGE (CODE ENGINE)    │
 │ • 4-Layer Runtime Prompt Compiler (-31% cut) │                    │ • Isolated Docker Daemon Sandbox  │
 │   _base + _depth_{grade} + role + _situation │                    │ • C, C++, Java, Python, JS +      │
 │ • Acharya (Science), Manthan (7-Step / 4-Cap │                    │   Piston v2 Drop-In Compatibility │
 │   Numericals), Yantra (CS & Engineering)     │                    │ • 7-Layer Isolation:              │
 │ • Dual-Collection ChromaDB + ONNX Embeddings │                    │   --network none, UID 10001,      │
 │   (pragnasetu_knowledge vs pragnasetu_site)  │                    │   read-only rootfs, 64 PIDs max,  │
 │ • Divā: High-Speed API Streaming Concierge   │                    │   cgroups CPU, 256MB RAM + 0 Swap │
 │ • Dual-Priority LLM Router:                  │                    │ • Batch Grader: Compile Once,     │
 │   P1: Ollama (gemma4:31b-cloud)              │                    │   Evaluate Suites (< 25ms C/C++)  │
 │   P2: Rate-Limited Google 4-Model Pool       │                    └───────────────────────────────────┘
 └──────────────────────┬───────────────────────┘                                      │
                        │                                                              ▼
                        ▼                                            ┌───────────────────────────────────┐
 ┌──────────────────────────────────────────────┐                    │  PRAGNA RELAY / POST (MAIL VPS)   │
 │      PERSISTENCE, QUOTA & SAFETY LEDGER      │                    │ • Postfix MTA + dkimpy (RSA-2048) │
 │ • PostgreSQL 16 + SQLite (Dev) + ChromaDB    │                    │ • 2-Stream Reputation Firewall:   │
 │ • Meter vs Ledger: Bills Message + Reply     │                    │   - Stream 1: pragnasetu.in       │
 │   Only (Excludes Prompt, RAG & History)      │                    │   - Stream 2: reports.pragnasetu  │
 │ • History Compaction: 8.3% Weight @ 40 Turns │                    │ • VERP Bounce Classifier (3-Way)  │
 │ • Tele-MANAS (14416) Safety + DPDP Rights    │                    │ • HTTP 409 Fail-Closed Suppression│
 └──────────────────────────────────────────────┘                    └───────────────────────────────────┘
```

---

### 📊 Production Engineering Benchmarks & Key Metrics

<div align="center">

| Production Metric | Target Standard | Dharsan's Architecture | Engineering Impact |
| :--- | :---: | :---: | :--- |
| **Time-To-First-Token (TTFT)** | `< 400ms` | **`< 240ms`** | Chunked SSE streaming pipelines with reactive client buffering |
| **Direct-Answer Leakage Mitigation** | `> 85%` | **`94.2%`** | Socratic restraint with 4-attempt ceiling, role precedence & 4-vector guard |
| **Prompt & History Compression** | Full Transcript | **`-31% Prompt` / `8.3% @ 40 Turns`** | Conditional 4-layer compiler + verbatim compaction (last 1 turn) + 900-word cap |
| **RAG & Divā Site Grounding** | `< 1.0 L2` | **`0.734` Chapter / `24/24` Divā** | Median L2 chapter distance `0.734` (`0.551` corrections) & `100%` Divā top-hit |
| **Code Sandbox Native Execution** | `< 100ms` | **`14.6ms – 21.4ms`** | Pragna Forge C/C++ (`-O3`) 50k Sieve, $O(N^3)$ Matrix & BFS under 256MB cap |
| **Code Sandbox Isolation Security** | Basic Chroot | **7-Layer Container Sandbox** | `--network none`, `--read-only`, `cap-drop=ALL`, UID 10001, 64 PIDs, 3s SIGKILL |
| **Email Authentication & Deliverability** | Standard SMTP | **100% PASS (SPF, DKIM, PTR, DMARC)** | Pragna Relay 2-stream reputation firewall + VERP bounce classifier + 409 fail-closed |
| **Automated Verification Suites** | Basic unit tests | **`883+ Passing Tests`** | 587 Core Backend + 210 Pragna Post + 86 Pragna Forge (+ 8 live Docker sandbox tests) |
| **Zero-Trust API & Schema Surface** | Monolithic Routes | **`155+` (Pragna) / `330+` (RoyalRP)** | Permission-gated endpoints across 29 Postgres tables & SQLite WAL + MySQL mirror |
| **Public Concierge Routing (Divā)** | Static FAQ / Blocking | **High-Speed API + SSE Stream** | Grounded RAG concierge with 24/24 top-hit accuracy, 0/8 URL leaks & Turnstile gate |

</div>

---

### 🛠️ The Full-Stack AI Arsenal

<div align="center">

| Domain | Stack & Technologies |
| :--- | :--- |
| **🧠 Cognitive AI & LLM Systems** | ![Socratic AI](https://img.shields.io/badge/Socratic_AI_Engines-06B6D4?style=flat-square&logoColor=white) ![LLM Orchestration](https://img.shields.io/badge/LLM_Orchestration-8A2BE2?style=flat-square&logo=openai&logoColor=white) ![Multi-Agent Systems](https://img.shields.io/badge/Multi--Agent_Systems-10B981?style=flat-square&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB_Vector_Store-FF6F00?style=flat-square&logoColor=white) ![ONNX Runtime](https://img.shields.io/badge/ONNX_u2netp_%26_MiniLM-005CED?style=flat-square&logo=onnx&logoColor=white) ![High-Speed LLM API](https://img.shields.io/badge/High--Speed_API_Routing-06B6D4?style=flat-square&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama_Local_LLM-000000?style=flat-square&logo=ollama&logoColor=white) ![Google Gemini Pool](https://img.shields.io/badge/Google_Model_Pool-4285F4?style=flat-square&logo=google&logoColor=white) |
| **💻 Reactive Frontend Surface** | ![React 19 & 18](https://img.shields.io/badge/React_19_%26_18-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) ![KaTeX](https://img.shields.io/badge/KaTeX_Math_Rendering-00D8A2?style=flat-square&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP_Orbits-88CE02?style=flat-square&logo=greensock&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand_State-443E38?style=flat-square&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **⚡ High-Throughput Backend & APIs** | ![Python FastAPI](https://img.shields.io/badge/Python_FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![Async SQLAlchemy](https://img.shields.io/badge/Async_SQLAlchemy_ORM-D71F00?style=flat-square&logoColor=white) ![Alembic](https://img.shields.io/badge/Alembic_Migrations-2B6CB0?style=flat-square&logoColor=white) ![Server-Sent Events](https://img.shields.io/badge/SSE_Streaming-010101?style=flat-square&logoColor=white) ![Lua](https://img.shields.io/badge/CitizenFX_Lua-2C2D72?style=flat-square&logoColor=white) |
| **🔒 Sandboxed Execution & Runtimes** | ![Docker](https://img.shields.io/badge/Docker_Daemon_Sandboxes-2496ED?style=flat-square&logo=docker&logoColor=white) ![Java](https://img.shields.io/badge/Java_25_%2F_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Paper & NeoForge](https://img.shields.io/badge/Paper_%2F_NeoForge_%2F_Fabric-5A8F3E?style=flat-square&logoColor=white) ![Roblox Luau](https://img.shields.io/badge/Roblox_Luau-00A2FF?style=flat-square&logo=roblox&logoColor=white) ![C](https://img.shields.io/badge/C_GCC--O3-A8B9CC?style=flat-square&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++17_G++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![Python Runtime](https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white) |
| **📮 Outbound Mail Infrastructure** | ![Postfix](https://img.shields.io/badge/Postfix_MTA-FF6600?style=flat-square&logoColor=white) ![DKIM](https://img.shields.io/badge/Cryptographic_DKIM_RSA2048-005571?style=flat-square&logoColor=white) ![SPF DMARC](https://img.shields.io/badge/SPF_DMARC_Alignment-10B981?style=flat-square&logoColor=white) ![VERP Classifier](https://img.shields.io/badge/VERP_Bounce_Ingestion-6366F1?style=flat-square&logoColor=white) |
| **💾 Distributed Persistence & Memory** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite WAL](https://img.shields.io/badge/SQLite_WAL_%26_Aiosqlite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL_Async_Mirror-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_Caches-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **🛡️ Infrastructure, Security & Systems** | ![Cloudflare](https://img.shields.io/badge/Cloudflare_Turnstile_%26_mTLS-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Linux](https://img.shields.io/badge/Linux_Ubuntu%2FRHEL-FCC624?style=flat-square&logo=linux&logoColor=black) ![Nginx](https://img.shields.io/badge/Nginx_Reverse_Proxy-009639?style=flat-square&logo=nginx&logoColor=white) ![UFW](https://img.shields.io/badge/UFW_Firewall_Perimeter-E95420?style=flat-square&logoColor=white) ![Pterodactyl](https://img.shields.io/badge/Pterodactyl_Panel-2B6CB0?style=flat-square&logoColor=white) |
| **🔧 Tooling, QA & Creative Studio** | ![Pytest](https://img.shields.io/badge/Pytest_Suites-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Blender bpy](https://img.shields.io/badge/Blender_bpy_MCP-F5792A?style=flat-square&logo=blender&logoColor=white) ![Blockbench](https://img.shields.io/badge/Blockbench_Voxel_MCP-1E88E5?style=flat-square&logoColor=white) ![PhotoCraft](https://img.shields.io/badge/PhotoCraft_Canvas_MCP-31A8FF?style=flat-square&logoColor=white) |

</div>

---

### 🚀 Flagship Engineering Projects

#### 1. 🧠 [Pragna Setu — First-Principles Socratic AI Educational Ecosystem](https://pragnasetu.in/)
*Stack: React 18 • TypeScript • Python FastAPI • PostgreSQL 16 • Alembic • ChromaDB • ONNX (`all-MiniLM-L6-v2`) • Ollama & Google Pool • High-Speed API Routing • KaTeX*
- **Tri-Tutor Pedagogical Engine**: Engineered 3 domain-isolated autonomous Socratic tutors powered by a **4-Layer Runtime Prompt Compiler** (`_base.md` + `_depth_{grade}.md` + role file + `_situation_*.md`, compressed **-31%** to **4,068–4,996 tokens**):
  - **Acharya (आचार्य)**: *Science & Concepts* (first-principles qualitative inquiry, upfront physical assumptions, NCERT derivations, board-exam trap identification).
  - **Manthan (मंथन)**: *Mathematics, Numerical Physics & Logic* (7-step `Given → To Find → Method → Formula → Substitution → Calculation → Sanity Check` skeleton, **5/5** skeleton compliance, **4-attempt ceiling** with `ROLE_PRECEDENCE` override).
  - **Yantra (यन्त्र)**: *Computing & Core Engineering* (line-by-line dry-run state trace tables, memory/loop boundary interrogation, complexity coaching without copy-paste answers).
- **The Depth Ladder & Dual Pedagogical Modes**: Automatically modulates mathematical rigor across **Class 10**, **Class 11–12 (JEE/NEET)**, and **B.Tech**; switches between **8-element Teaching Mode** and **Guided Practice** (solving an analogous problem with different numbers).
- **Dual-Priority LLM Router & Token Economics**: Streams via **Ollama (`gemma4:31b-cloud`)** with pre-emptive rate-limited failover across a 4-model Google pool (`gemini-3.5-flash-lite`, `gemma-4-31b-it`, `gemma-4-26b-a4b-it`, `gemini-3.1-flash-lite`) with `low` thinking level, thought-part filtering, **900-word reply ceiling**, **8.3% payload weight** at 40 turns (`RECENT_TURNS_VERBATIM = 1`), and **Meter vs. Ledger** accounting (charging students strictly for `⌊len(message)/4⌋ + completion_tokens` + `1,000` flat image tokens, excluding prompt/RAG/history overhead).
- **Three-Tier RAG & Dual-Collection Isolation**: Embedded ChromaDB separates tutor knowledge (`pragnasetu_knowledge`, **0.734** median L2 chapter distance, **0.551** corrections) from Divā's public corpus (`pragnasetu_site`), ranking `Priority 0` teacher corrections over `Priority 1` curriculum (hard-filtered by grade) and `Priority 2` NCERT reference material.
- **Divā (दिवा) Public Concierge**: High-speed API-routed SSE streaming concierge serving `pragnasetu.in` and `dharshan.pragnasetu.in` (migrated off the legacy 0.8B local GGUF worker) with **24/24 (100%)** top-hit accuracy, **0/8** fabricated URLs (deterministic `site_pages.py` link injection), and a 4-tier edge gate (Cloudflare Turnstile, HMAC-SHA256 tokens, sliding IP limits, regex filter).
- **Chapter Runs, Practice Lab & Exams Alpha (`v0.5.3`)**: Dynamic reading time estimates (`Words/180 wpm + Questions×45s`), server-side marked chapter quizzes with qualitative mastery bands (*Solid*, *Almost There*, *Worth Another Look*), on-demand `assessment_integrity` timing analysis (`hurried` <4s median, `metronomic` <1s pstdev), and an alpha **4-step handwritten paper pipeline** (paper-first → photo upload → mandatory student OCR review → 3-part diagnostic grading).
- **Adversarial Defense, DPDP Privacy & Safety**: 4-vector Prompt Guard (server transcript authority, `BEGIN/END QUOTED MATERIAL` fence defanging, non-blocking `_situation_injection.md` reframing, `MUST_NOT_MATCH` persistence heuristics), 4 automated review signals (`was_reexplanation`, `was_direct_request`, `truncated`, `rating < 0`), **Tele-MANAS (`14416`)** crisis intervention, per-device `jti` session revocation, 15-day retention, and **587 passing backend tests** + offline eval harness (`backend/evals/`).

#### 2. ⚡ [Pragna Forge — High-Performance Sandboxed Code Execution Engine](https://pragnasetu.in/)
*Stack: Python FastAPI • Docker Daemon API • Linux cgroups • GCC/G++ (`-O3`) • OpenJDK 17/21 • Node.js • Pyodide WASM Fallback • Nginx*
- **7-Layer Ephemeral Sandbox Defense**: Replaced Piston with a fail-closed isolated execution engine:
  - **Zero Network**: `--network none` complete network namespace isolation.
  - **Filesystem Immutability**: Read-only root filesystem (`--read-only`), `cap-drop=ALL`, executing under unprivileged `UID 10001` with ephemeral 64MB tmpfs.
  - **Resource Exhaustion Shields**: `max 64 PIDs` (fork bomb guard), cgroups 1.0 CPU core quota, 3s–5s hard SIGKILL timeout, 128MB–256MB RAM + 0 swap, and 64KB stdout/stderr truncation.
  - **Strict Fail-Closed Guarantee**: Returns HTTP 503 if Docker is down—untrusted code never executes on the host, while client-side Pyodide/Web Worker fallback covers local browser practice (never graded submissions).
- **Batch Evaluation & Piston v2 Compatibility**: Compiles student code once (`-O3 -std=c++17` / `javac`) and evaluates multi-test-case suites sequentially (`POST /api/v1/batch`), plus drop-in `/api/v2/execute` Piston compatibility and Cloudflare Origin mTLS.
- **Empirical Sandbox Benchmarks** *(2 vCPU Xeon @ 2.50GHz, 256MB RAM, 0 swap — 50k Sieve, $O(N^3)$ Matrix Mult, 50k BFS, 100k Sort, Hash Rounds)*:
  - **C (`-O3`)**: **0.0146s (14.6ms)** (0.48% of 3.0s cap) • **C++ (`-O3`)**: **0.0214s (21.4ms)** (0.71% of cap)
  - **Python 3.11**: **0.0403s (40.3ms)** (1.34% of cap) • **Node.js 18**: **0.2214s (221.4ms)** • **Java 17**: **0.4319s (431.9ms)**
- **Pre-Flight Security Audits**: **86 passing tests** (+ 8 live Docker daemon tests enforced via `REQUIRE_DOCKER_SANDBOX_TESTS=1` during `deploy.sh`).

#### 3. 📮 [Pragna Relay (Pragna Post) — Self-Hosted Outbound Mail Engine](https://pragnasetu.in/)
*Stack: Python FastAPI • Postfix MTA • dkimpy (RSA-2048) • SQLite • Linux Systemd • Nginx*
- **Two-Stream Reputation Firewall**: Splits outbound delivery across isolated signing identities so parent feedback never impacts account security mail:
  - **Stream 1 (Transactional: `pragnasetu.in`)**: Verification & password resets; strictly forbids `List-Unsubscribe` headers.
  - **Stream 2 (Guardian Reports: `reports.pragnasetu.in`)**: Weekly parent summaries with mandatory RFC-8058 one-click unsubscribe.
- **VERP Bounce Classifier & HTTP 409 Fail-Closed Rule**: Routes DSNs via `bounces+<id>@bounce[.reports].pragnasetu.in` into an automated classifier (Hard Bounce `5.1.1` → immediate suppress; Soft `4.x.x` → exponential backoff; Policy `5.7.x` → never suppress). Suppressed addresses return HTTP 409 and **never fall back** to Brevo, protecting external sender reputation.
- **Verified Deliverability & Privacy**: **100% PASS** across SPF, DKIM (RSA-2048), PTR (`mail.pragnasetu.in`), and DMARC; zero subject/body logging to disk; backed by **210 passing automated tests**.

#### 4. 🔐 [Dconfig — End-to-End Encrypted Minecraft Config Panel & Plugin](https://dconfig.in)
*Stack: Java 25 (Paper / Purpur / Spigot / Folia 26.1–26.3) • React • TypeScript • CodeMirror 6 • Python FastAPI • AES-256-GCM / ECDH • PostgreSQL*
- **Zero-Inbound-Port Outbound Relay**: Server plugin establishes one outgoing WebSocket connection; browser and plugin negotiate ephemeral **ECDH + signed identity keys + HKDF + AES-256-GCM** with rising counters so the FastAPI relay forwards ciphertext only.
- **IDE-Grade YAML Studio & Live Previews**: Built CodeMirror 6 raw YAML editing with plain-English diagnostics, MiniMessage/gradient colour studio, schema-driven Form & Tree editors (`dconfig.yml`), live player-accurate MOTD/chat/tab/scoreboard previews, and atomic `.dconfig-backups` rollbacks.
- **In-Game Paper Dialogs & Team RBAC**: Supports Paper in-game dialog UI (`/dconfig`), Owner/Manager/Viewer roles, masked secrets, and SSH-style fingerprint pinning.

#### 5. 🎮 [RoyalRP — Zero-Trust Architecture & Micro-Economic Engine for FiveM](https://github.com/DharshanTeja/royalrp)
*Stack: React 18 (CEF NUI) • CitizenFX Client Lua • FXServer Node.js • Python FastAPI • ONNX Runtime (`u2netp`) • SQLite WAL & Async MySQL Mirror*
- **Four-Tier Unidirectional Architecture**: Strict downward state flow across (1) single shared CEF/React 18 frame (`royalrp-framework` sole `ui_page`), (2) passive Client Lua (`GetGroundZFor_3dCoord`, owns zero numbers), (3) authoritative FXServer Node.js trust boundary (`session.js::payout()` single-writer invariant), and (4) **330+ authenticated FastAPI endpoints**.
- **Quote-at-Issue & Spatial Clamps**: Job quotes (`Q_issued`) are computed pre-leg and burned atomically with single-use stage tokens; trucking takes **3 client intents only** (`requestData`, `accept`, `cancel`) while taxi integrates distance clamped by `Δd ≤ v_max · Δt`.
- **RoyalOS Mobile Operating System**: Integrated OS with **20 native applications** (Banking, Snapmatic, Bleeter, Marketplace, Maps, Garage, Dialer, etc.), **4 handset tiers** (`Burner` $500 → `Royal Ultra` $60,000), **2 SIM networks** (`RONE 4G` $500 @ 1.5 MB/s vs `RLINK 5G` $2,500 @ 6 MB/s), and prepaid micro-metering (`$1.50/min`, `$0.25/SMS`, `$0.05/MB`).
- **u2netp ONNX Matting & Alpha Decontamination**: Embedded `u2netp` pipeline with `320×320` Lanczos downscale, premultiplied alpha, and analytical sky-halo removal: $F_{\text{true}} = (C_{\text{observed}} - (1 - \alpha) \cdot B_{\text{estimated}}) / \alpha$.
- **Macroeconomic Systems & Dual Persistence**: **14 freight routes across 4 truck classes** (`$1,200`–`$40,000` payouts), **22 polygon farming zones** (per-zone humidity/sun irradiance), idempotent hourly `paycheck_entries` settlement, source-keyed private routing buckets (`SetRoutingBucketPopulationEnabled(bucket, false)`), and **SQLite WAL primary** (`busy_timeout=5000, synchronous=NORMAL`) + async MySQL mirror + atomic `tempfile + os.replace` JSON writes *(per paper §07, tick time & CCU remain honestly marked unmeasured until live load testing)*.

#### 6. 🚂 [Create: Railbound — Survival-Craftable Single-Item Trains for Create](https://github.com/DharshanTeja/Create-Railbound)
*Stack: Java 21 • Minecraft 1.21.1 • NeoForge 21.1 • Create 6.0.10+ • Mixins • Python & Blockbench (`buildSrc`)*
- **Single-Item Native Create Trains (`Release 1.1`)**: Complete Steam Tank Locomotive, Passenger Coach, **160-stack Box Van**, and **144-bucket Tank Wagon** engineered over invisible structural block layouts for 100% Create schedule, station, signal, and Portable Storage/Fluid Interface compatibility.
- **Steam Simulation & Articulated Couplers**: Coal-fired boiler steam pressure driving tractive pull, trackside Water Crane refilling, wheel-synced chuffs & smoke, station-synced sliding doors, and curve-following knuckle couplers with animated closing jaws, gangway bellows, and survival sequenced-assembly / Mechanical Crafter recipes.

#### 7. 🚜 Dfarming — Cross-Loader Realistic Farming & 4-Season Simulator
*Stack: Java 25 • Minecraft 26.3 • Fabric & NeoForge • Mixins • glTF (`.glb`) / Blender • Gradle*
- **Force-Based Vehicle & Implement Physics (`v0.1.0 Alpha`)**: Zero-dependency mod featuring Tractor, Combine Harvester (`2,500 kg`), Crop Wagon (`6,000 kg`), Car, 3-block Cultivator, and 3-block Seeder (`300 kg`) powered by an engine torque curve, automatic gearbox, cargo/trailer mass, 8-surface grip, terrain suspension, auto-hitching, and jackknife limits.
- **glTF Loader, Seasons & Live Mapping**: Custom `.glb` model loader with shape-accurate collision, procedural sound synthesis, 4-season foliage/snow/ice simulation (Sodium- and shader-safe), live block-textured Minimap & World Map, and automated Fabric in-game tests (`runClientGameTest`).

#### 8. 🎨 Dcosmetics — Cross-Edition 3D Cosmetics & Aura Engine
*Stack: Java 25 (Paper 26.2+) • PacketEvents 2.14.0 (Shaded) • SQLite • Floodgate / Bedrock • Adventure NBT • JUnit 5*
- **400+ Original Cosmetics Across 15 Categories (`v3.8.0`)**: Covers Wear (*Hats, Back, Titles*), Effects (*Auras, Trails, Arrow trails, Death effects*), Companions (*Pets, Balloons, Miniatures*), and Fun (*Mounts, Morphs, Gadgets, Emotes, Music*).
- **Packet Attachment & Cross-Edition UI**: Attaches 3D `Dpack` hat/back models via relocated PacketEvents, renders native Paper Dialogs (Java) and Floodgate Forms (Bedrock), projects image-driven particle auras, and persists wardrobes in SQLite (`closet.db`).

#### 9. 🏭 Crude Street (Tycoon Sim) — Multiplayer Roblox Industrial Tycoon
*Stack: Roblox Luau • Roblox Studio (`V1-build.rbxl`) • DataStore • Blender (`.glb`) • PBR `SurfaceAppearance`*
- **Server-Authoritative Economy & PvP Heists**: 6-plot oil & energy tycoon featuring **10 Oil Drill tiers** (`1/s → 1M/s`), **8 Refinery tiers** (`1K → 1B` cap), deterministic `os.time()` Market Exchange (`60s`), 5m Special Restock, 2h Flash Deals, 3h VIP Oil Broker, Rebirth scaling, and server-validated Refinery carry-back heists (`35%` share, slowed Carry WalkSpeed, `14`-stud intercept).
- **Blender-to-Studio 3D Pipeline**: Custom `.glb` Drills (with Tier 6–10 auras), 6 Shop Booths, Company Island, 3D Leaderboards, `186` PBR plot wall instances, and a `107`-chevron `BulkMoveTo` closed-loop treadmill.

#### 10. ⚡ Nexus Game Panel — Containerized Server Orchestration Dashboard
*Stack: TypeScript • React • Tailwind CSS • Python • MySQL • Docker*
- **Automated Lifecycle Management**: Built an orchestration bridge connecting the core management API directly to Docker daemon worker nodes for dynamic server creation, restarts & telemetry.
- **Non-Blocking Sync**: Surmounted complex asynchronous event mismatches between frontend state and background container hooks to guarantee real-time telemetry streaming.

#### 11. 🤖 Discord Bot Ecosystem — High-Concurrency Automation & Audio Streaming
*Stack: Python • Discord.py • RCON Protocol • LavaSrc • MySQL*
- **Packet Synchronization**: Resolved critical player kick loops in high-density Minecraft servers by aligning RCON packet dispatch intervals with LuckPerms permission tables.
- **24/7 Media Streaming**: Overcame library-level memory leaks in LavaSrc with custom background performance overrides to sustain uninterrupted high-fidelity audio streams.

#### 12. 🏢 [Harey Bharath Services — Enterprise Web Platform & Recruitment Portal](https://hareybharath.com)
*Stack: React 19 • TypeScript • Tailwind CSS • Node.js*
- **Corporate Architecture Migration**: Spearheaded technological transition from legacy static HTML to a scalable, type-safe React + TypeScript ecosystem.
- **Full-Funnel Recruitment Pipeline**: Engineered Careers and Candidate Tracking subsystem with an accessible, responsive design system.

#### 13. 🛍️ [MyCan — Heritage Brand Luxury E-Commerce](https://mycan.in)
*Stack: React • TypeScript • Tailwind CSS • Framer Motion*
- **Cinematic Visual Storytelling**: Engineered luxury digital storefront for a 65-year heritage food brand (est. 1957) with optimized cinematic media pipelines and fluid product discovery.

---

### 📑 Architectural Research & Whitepapers

<div align="center">

| Title & Investigation | Domain | Date | Status |
| :--- | :--- | :---: | :---: |
| **[Pragna Setu: Designing a Socratic AI Tutor That Refuses to Answer](https://pragnasetu.in/)**<br><sub>*V1.17.0 (22 pp.) — Restraint as a System Property, 4-Layer Prompt Compiler, Dual-Collection RAG (`0.734` L2), Divā Concierge, Meter-vs-Ledger Economics & DPDP Governance*</sub> | **AI & LLM Systems** | Sep 2026 | `Published Whitepaper` |
| **[RoyalRP: A Zero-Trust Architecture and Micro-Economic Engine for GTA V Roleplay Servers](https://github.com/DharshanTeja/royalrp)**<br><sub>*Series 2026.1 — Four-Tier Unidirectional State Flow, Single-Writer `payout()` Invariant, Quote-at-Issue Verification, RoyalOS (20 Apps, 4 Handsets), `u2netp` Alpha Decontamination & SQLite WAL Persistence*</sub> | **Distributed Systems** | Nov 2026 | `Published Whitepaper` |
| **[Inside Pragna Forge & Pragna Relay: Isolated Code Sandboxes & Self-Hosted Mail Reputation](https://pragnasetu.in/)**<br><sub>*7-Layer Ephemeral Docker Sandboxing (`--network none`, sub-25ms C/C++ batch grading) & Two-Stream DKIM/VERP Bounce-Classified Outbound Mail Architecture*</sub> | **Systems & Security** | Sep 2026 | `Engineering Notes` |

</div>

---

### 💼 Professional Journey

```text
[2026 - PRESENT] Founder & Lead Systems Architect • Pragna Setu (Bangalore, IN)
                 • Founded and architected the multi-subdomain Socratic AI educational ecosystem (pragnasetu.in).
                 • Engineered low-latency dual-priority LLM streaming orchestration (<240ms TTFT) with 3 domain-isolated
                   pedagogical tutors (Acharya, Manthan, Yantra), 4-layer prompt compiler (-31%) & 4-vector prompt guard.
                 • Built Pragna Forge: 7-layer isolated Docker sandbox executing C, C++, Java, Python & JS (<25ms C/C++).
                 • Built Pragna Relay (Post): Self-hosted Postfix/DKIM mail engine with VERP bounce classification & 2-stream firewall.
                 • Built Divā: High-speed API-routed SSE AI concierge bridging platform & portfolio (24/24 retrieval accuracy).
                 • Architected 155+ permission-gated zero-trust RBAC routes across 29 PostgreSQL tables & 883+ automated tests.

[2025 - PRESENT] Software Engineer • Harey Bharath Services (Bangalore, IN)
                 • Engineering full-stack web applications, business logic, and recruitment dashboards.
                 • Migrating enterprise systems from legacy static codebases to modern React/TypeScript.
```

---

### 📜 Verified Credentials & Certifications

- 🏅 **AI, Machine Learning & Data Science Specialization (3-Month Intensive)** — *IIDT* (April 2024)
- 🐍 **Python & Advanced Problem Solving Certificate** — *HackerRank* (September 2023)
- 💡 **Innovation & Entrepreneurship Impact Lecture** — *B.Tech College* (September 2021)

---

### 📊 Real-Time GitHub Telemetry & Stats

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=DharshanTeja&style=for-the-badge&color=06B6D4&labelColor=18181B" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/DharshanTeja?style=for-the-badge&logo=github&color=10B981&labelColor=18181B" alt="Followers" />
  <img src="https://img.shields.io/badge/System-High_Throughput-7928CA?style=for-the-badge&logo=cpu&logoColor=white" alt="Throughput" />
</div>

<br />

<div align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=DharshanTeja&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=06B6D4&icon_color=10B981&text_color=9CA3AF" alt="GitHub Stats" height="165" />
  &nbsp;
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=DharshanTeja&theme=tokyonight&hide_border=true&background=0D1117&stroke=06B6D4&ring=06B6D4&fire=10B981&currStreakLabel=06B6D4" alt="GitHub Streak" height="165" />
</div>

---

### 📬 Connect Protocol & Network Nodes

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dharshan-teja-6493b4255/)
[![Portfolio](https://img.shields.io/badge/Live_Portfolio-06B6D4?style=for-the-badge&logo=react&logoColor=white)](https://github.com/DharshanTeja/Portfolio)
[![Email](https://img.shields.io/badge/Direct_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dharshantejamsk@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dharshan__chowdary/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-+91_8309342795-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/918309342795)

<br />

```bash
# Clone the portfolio or initialize high-priority collaboration
git clone https://github.com/DharshanTeja/Portfolio.git
curl -sL https://pragnasetu.in/ || echo "Let's architect the future of intelligent systems together."
```

⭐ *Crafted with precision by Dharsan Theja. If you find these architectures valuable, feel free to drop a star!*

</div>
