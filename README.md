<p align="center">
  <img src="assets/hero.svg" alt="Arman — Frontier AI Systems, GPU Inference &amp; Low-Level Engineering" width="100%" />
</p>

<p align="center">
  <a href="https://armstep.com/"><img src="https://img.shields.io/badge/Website-armstep.com-140f21?style=flat-square&logo=safari&logoColor=c4b5fd&labelColor=09070f" alt="Website" /></a>
  <a href="https://flowtc.xyz/"><img src="https://img.shields.io/badge/Building-flowtc.xyz-140f21?style=flat-square&logo=lightning&logoColor=a78bfa&labelColor=09070f" alt="flowtc.xyz" /></a>
  <a href="https://github.com/armansw/frontier-6gb-uncensored"><img src="https://img.shields.io/badge/Flagship-749B%20on%206GB%20GPU-140f21?style=flat-square&logo=nvidia&logoColor=c4b5fd&labelColor=09070f" alt="frontier-6gb-uncensored" /></a>
  <a href="https://github.com/armansw/virelia"><img src="https://img.shields.io/badge/Orchestrator-Virelia-140f21?style=flat-square&logo=sparkles&logoColor=a78bfa&labelColor=09070f" alt="Virelia" /></a>
</p>

---

### Focus

I engineer **frontier AI inference infrastructure, high-frequency trading systems, streaming platforms, RAG pipelines, and autonomous multi-agent control planes** — taking ambitious ideas from zero-level kernels all the way to live production products.

- **GPU Inference & Quantized MoE Runtimes:** Unlocked fused Triton kernels (`rtr0p5`, `rtr2`, `rtr4`, `lm6`, FP8) on Ada Lovelace (`SM 8.9`), designed 3-tier `VRAM → Pinned Host RAM → NVMe SSD` streaming + chunked DSpark speculative decoding + exact algebraic weight-orthogonalized abliteration (`< 2 MB` cartridges, zero re-quantization loss).
- **Production Products Shipped:** Built **Black Swan Terminal** (HFT & algorithmic trading infrastructure / strategy mining), **ReelRuby** (scalable video streaming platform), **flowtc.xyz**, and production **AI / RAG** knowledge & automation systems.
- **Autonomous Multi-AI Systems:** Built **Virelia**, a zero-dependency Node.js + frameless GTK3/WebKit2 desktop app, React Native mobile app (`.apk`), macOS desktop app (`.dmg`), and Telegram Mini App unifying local uncensored GPU models with Claude Code, Codex CLI, Grok Build, Antigravity, and SSH server fleets.
- **Numerical & Memory-Bounded Systems:** Zero-dependency Rust scientific computing (Cholesky + optimal-knot clamped B-splines at `< 1e-11` reference error) and hard-memory-capped streaming security scanners (`500 MB+` JSON payloads parsed under a `150 MB` RAM ceiling).

---

### Shipped Products & Production Systems

| Product | Domain | What I Built |
|---|---|---|
| **Black Swan Terminal** | `HFT · Algo Trading · Quant` | Low-latency algorithmic trading infrastructure, automated strategy mining, real-time execution analytics, and risk controls. |
| **ReelRuby** | `Streaming · High-Scale Web` | End-to-end streaming media platform engineered for smooth multi-instance playback, horizontal load balancing, and production reliability. |
| **AI / RAG Pipelines** | `LLMs · Retrieval · Agents` | Production Retrieval-Augmented Generation, semantic search, tool-calling agent workflows, and private on-premise LLM deployments. |
| **[flowtc.xyz](https://flowtc.xyz/) & [armstep.com](https://armstep.com/)** | `Full-Stack · Product` | Live web products built end-to-end across backend APIs, real-time UI, infra deployment, and security hardening. |

---

### Flagship Open-Source Engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/frontier-6gb-uncensored"><strong>frontier-6gb-uncensored</strong></a> &nbsp;<code>Python · Triton · CUDA</code><br/><br/>
      Run <strong>DeepSeek-V4.1 (749B MoE + Engram)</strong>, <strong>Qwen4-35B</strong>, and <strong>Inkling-2-Mini</strong> locally on <strong>4–6 GB consumer GPUs</strong> down to <code>1.83 GiB</code> peak VRAM.<br/><br/>
      <sub>• Ada Lovelace (SM 8.9) fused Triton kernels &amp; async double-buffered dense spine<br/>• 3-tier VRAM → Host RAM LRU → QD=16 NVMe streaming + chunked DSpark<br/>• Bundled <code>&lt;2 MB</code> norm-preserving signed abliteration cartridges (zero calibration wait)</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/virelia"><strong>virelia</strong></a> &nbsp;<code>Node.js · GTK3/WebKit2 · PWA</code><br/><br/>
      <strong>Frameless Claude-Desktop-style Multi-AI Orchestrator</strong> unifying local uncensored GPU models, AI subscriptions (Claude Code, Codex, Grok, Antigravity) &amp; cloud APIs.<br/><br/>
      <sub>• Native frameless Linux desktop app + Mobile PWA + Telegram Mini App<br/>• Live HTML/SVG Artifacts preview, Extended Thinking, Web Search &amp; 6-step local agent loop<br/>• AES-256-GCM BYOK vault, 1-click ed25519 SSH server fleet &amp; Git commit workflow</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/Spyline"><strong>Spyline</strong></a> &nbsp;<code>Rust · Zero Dependencies</code><br/><br/>
      High-precision <strong>weighted least-squares clamped B-spline curve fitting</strong> with automatic optimal interior-knot placement and self-contained Cholesky solver.<br/><br/>
      <sub>• Zero external runtime crates — complete De Boor evaluation &amp; knot derivatives<br/>• Verified <code>&lt; 1e-11</code> relative numerical parity against Apache Commons Math reference<br/>• Automated CI, documentation deployment &amp; release pipeline</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/oxsecurity-home-assignment"><strong>Code Guardian</strong></a> &nbsp;<code>TypeScript · Node.js · GraphQL</code><br/><br/>
      Production vulnerability scanning service wrapping Trivy that <strong>stream-parses 500 MB+ JSON reports</strong> under a strict <strong>150 MB hard memory ceiling</strong> (page cache included).<br/><br/>
      <sub>• Dual REST + GraphQL API with live memory telemetry &amp; 100-repo stress self-test<br/>• Zero-install cross-platform bootstrapper with SHA-256 binary verification<br/>• Live deployment &amp; architecture diagrams</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/architecture.svg" alt="3-Tier GPU Inference and Virelia Control Plane Architecture" width="100%" />
</p>

---

### Technical Stack

| Domain | Core Technologies |
|---|---|
| **AI Inference & ML Systems** | PyTorch · Triton (CUDA SM 8.9+) · MoE Quantization (`rtr0p5/2/4`, FP8/MXFP4) · Speculative Decoding · Abliteration · RAG & Vector Search |
| **Quant, Trading & Streaming** | HFT / Algorithmic Trading · Strategy Mining · Low-Latency Event Streams · Real-Time Video Streaming · Load Balancing |
| **Systems & Backend** | Rust · C++ · Python · TypeScript / Node.js · Linux / systemd · NVMe `preadv` / DMA · GraphQL · REST · SSE |
| **Desktop, Mobile & Agents** | React Native (Expo) · Electron · GTK3 / WebKit2 · PWA · Telegram Mini Apps · MCP · Multi-Agent Orchestration · SSH Automation |
| **Security & Web3** | Trivy · AES-256-GCM · `ed25519` · Solidity · Hardhat · On-Chain Analytics |

---

### Let's Build

Open to high-leverage conversations on **frontier AI inference, GPU kernels, autonomous developer tooling, and founding / staff systems roles**.

- **Web:** [armstep.com](https://armstep.com/) · [flowtc.xyz](https://flowtc.xyz/)
- **Location:** Armenia (working globally across EU & US timezones)
