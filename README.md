<p align="center">
  <img src="assets/hero.svg" alt="Arman Stepanyan — 2x CTO, Founder, Quant &amp; AI Systems Architect" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arman-stepanyan-67412a146"><img src="https://img.shields.io/badge/LinkedIn-Arman%20Stepanyan-140f21?style=flat-square&logo=linkedin&logoColor=c4b5fd&labelColor=09070f" alt="LinkedIn" /></a>
  <a href="https://armstep.com/"><img src="https://img.shields.io/badge/Website-armstep.com-140f21?style=flat-square&logo=safari&logoColor=c4b5fd&labelColor=09070f" alt="armstep.com" /></a>
  <a href="https://flowtc.xyz/"><img src="https://img.shields.io/badge/Founder-FlowTC-140f21?style=flat-square&logo=lightning&logoColor=a78bfa&labelColor=09070f" alt="FlowTC" /></a>
  <a href="https://blackswanterminal.xyz/"><img src="https://img.shields.io/badge/Founder-BlackSwan%20Terminal-140f21?style=flat-square&logo=chartdotjs&logoColor=a78bfa&labelColor=09070f" alt="BlackSwan Terminal" /></a>
</p>

---

### About

**Two-time CTO / Lead Architect** and **Founder of two crypto-fintech businesses**, building production systems since **2017** across **crypto fintech, quantitative trading, blockchain infrastructure, frontier AI inference, streaming platforms, and full-stack architecture**.

**M.S. (2023) & B.S. (2021) in Computer Science** from the **Moscow Institute of Physics and Technology (MIPT)**. Has hired, mentored, and led engineering teams of up to **50** across **New York, Vilnius, Paris, Munich, Los Angeles, and Yerevan**. Active in crypto perpetual futures with own capital since 2021. Speaks **English & Russian**.

---

### Experience Timeline

| Role | Company &amp; Location | Period | Impact |
|---|---|---|---|
| **Founder** | **[BlackSwan Terminal](https://blackswanterminal.xyz/)** | 2026 – Present | Crypto market-data &amp; research platform covering **~1,300 perpetual futures** (Binance, Bybit, Hyperliquid) with **29 MCP analytics tools** for AI agents. Held-out Strategy Lab: two strategies trade live on prop firm accounts (**+57.5% &amp; +22.5% OOS**, Sharpe **1.42 / 1.43**, max DD **5.2% / 1.8%**). |
| **Founder** | **[FlowTC](https://flowtc.xyz/)** | 2025 – Present | Automated **OTC crypto exchange** for institutions &amp; private brokers. Multi-venue order-book aggregation with best-rate locking, escrow, and automatic hedging. Negotiated white-label licensing &amp; JV terms with a brokerage partner. |
| **CTO / Lead Architect** | **Wolfe Worldwide** · New York | 2024 – 2026 | Onboarded **$500K+** into Solana LP-mining DeFi strategies. Led teams up to **50**; instituted code review &amp; unit-test release gates; transitioned the org to **AI-agent workflows with Claude Code**. |
| **CTO / Lead Architect** | **Dokdo UAB** · Vilnius | 2023 – 2024 | Launched **Solar Cards** (Wikipay integration) &amp; **Solar Mobile Wallet**. Integrated payment, wallet &amp; exchange providers on systems handling **~1M transactions/min** across Solana, Ethereum &amp; Solar. |
| **Lead Blockchain Engineer** | **Superlocal** · Venice | 2022 – 2023 | Designed `LOCAL` token &amp; NFTs on Solana and authored the crypto-economics white paper, tuned with offline **adversarial simulations (up to 49% bad actors)** and tracked against live metrics. |
| **Full Stack &amp; Blockchain Team Lead** | **Serenity Shield** · Paris | 2022 | Built the **Solana ↔ Secret Network cross-chain bridge** as an **idempotent, event-sourced state machine** (zero lost or doubled transfers), plus ETH↔SOL NFT contracts &amp; security reviews. |
| **Earlier Engineering Roles** | **Slash.Digital** (Munich) · **Wolf Games** (Paris) · **Tribe** (LA) · **SAS** (Yerevan) | 2017 – 2022 | Lead Full Stack &amp; AI Engineer (Django/React fund dashboard + AI recommendation engine), Solidity smart contracts, Web3 platforms, and **LSTM+attention time-series backend** (cut WAPE/WMAPE error by **~4%** vs ARIMA). |

---

### Shipped Products & Research

| Product | Domain | Highlights |
|---|---|---|
| **[BlackSwan Terminal](https://blackswanterminal.xyz/)** | `Quant · MCP · Perps` | ~1,300 perpetual futures across Binance, Bybit &amp; Hyperliquid, 29 analytics tools served over **MCP**, Strategy Lab with held-out verification, live prop-firm execution. |
| **[FlowTC](https://flowtc.xyz/)** | `Fintech · OTC · Hedging` | Multi-venue OTC engine quoting fixed rates across aggregated order books with escrow &amp; automatic hedging. |
| **The Liquidation Field** | `Formal Verification · Quant` | Mathematical model of liquidation cascades in perpetual futures — core properties **formally verified in Lean 4** and validated via Monte Carlo simulation. |
| **PolyEdge** | `Polymarket · Rust/tokio` | Prediction-market trading system with strategy scanners, risk layer, EIP-712 signing &amp; maker-first execution engine (rebuilt as a single Rust/tokio binary). |
| **Solana Sniping Engine** | `HFT · Low-Latency` | Validator data-stream detection, pre-signed transactions, dynamic priority fees, bundle tips &amp; multi-path sending — running live with own capital. |
| **ReelRuby** | `Streaming · Scale` | Scalable video streaming web platform engineered for multi-instance playback, load balancing &amp; production reliability. |
| **AI / RAG Systems** | `LLMs · Retrieval` | Production Retrieval-Augmented Generation pipelines, semantic search, tool-calling agents &amp; private on-premise LLM deployments. |

---

### Flagship Open-Source Engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/frontier-6gb-uncensored"><strong>frontier-6gb-uncensored</strong></a> &nbsp;<code>Python · Triton · CUDA</code><br/><br/>
      Run <strong>DeepSeek-V4.1 (749B MoE + Engram)</strong>, <strong>Qwen4-35B</strong>, and <strong>Inkling-2-Mini</strong> locally on <strong>4–6 GB consumer GPUs</strong> down to <code>1.83 GiB</code> peak VRAM.<br/><br/>
      <sub>• Ada Lovelace (SM 8.9) fused Triton kernels &amp; async double-buffered dense spine<br/>• 3-tier VRAM → Host RAM LRU → QD=16 NVMe streaming + chunked DSpark<br/>• Bundled <code>&lt;2 MB</code> norm-preserving signed abliteration cartridges</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/virelia"><strong>virelia</strong></a> &nbsp;<code>Node.js · React Native · Electron</code><br/><br/>
      <strong>Frameless Claude-Desktop-style Multi-AI Orchestrator</strong> unifying local uncensored GPU models, Claude Code, Codex, Grok, Antigravity &amp; cloud APIs.<br/><br/>
      <sub>• Native <strong>Linux</strong> (GTK3/WebKit2), <strong>macOS</strong> (<code>.dmg</code>), <strong>Android</strong> (React Native <code>.apk</code>) &amp; <strong>Telegram Mini App</strong><br/>• Live Artifacts preview, Extended Thinking, Web Search &amp; autonomous local tools<br/>• AES-256-GCM BYOK vault, 1-click ed25519 SSH fleet &amp; Git commit workflow</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/armansw/Spyline"><strong>Spyline</strong></a> &nbsp;<code>Rust · Zero Dependencies</code><br/><br/>
      High-precision <strong>weighted least-squares clamped B-spline curve fitting</strong> with automatic optimal interior-knot placement &amp; self-contained Cholesky solver.<br/><br/>
      <sub>• Zero external runtime crates — complete De Boor evaluation &amp; knot derivatives<br/>• Verified <code>&lt; 1e-11</code> relative numerical parity against Java reference<br/>• Automated CI, documentation deployment &amp; release pipeline</sub>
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
| **Trading, Quant &amp; Research** | Perpetual Futures (Binance, Bybit, Hyperliquid) · Market Microstructure (Order Book, CVD, Funding, OI, Liquidations) · Backtesting &amp; Held-Out Verification · Lean 4 · Monte Carlo · DuckDB · Parquet · CCXT · Hedging &amp; Risk Layers |
| **Blockchain, Fintech &amp; Web3** | Solana (Validator Streams, Pre-Signed TX, Priority Fees, Bundle Tips) · Ethereum / EVM · Solidity · EIP-712 · Secret Network · Cross-Chain Bridges · Cards, Wallets &amp; Payment Integrations · Token Economics |
| **AI Inference &amp; ML Systems** | PyTorch · Triton (CUDA SM 8.9+) · MoE Quantization (`rtr0p5/2/4`, FP8/MXFP4) · Speculative Decoding · Abliteration · RAG &amp; Vector Search · LSTM w/ Attention · MCP · Claude Code Workflows |
| **Languages, Systems &amp; Apps** | Rust (`tokio`) · C++ · Python (Django) · TypeScript / Node.js (Fastify, Prisma) · Go · React · React Native (Expo) · Electron · GTK3/WebKit2 · PostgreSQL · MongoDB · Trivy · Linux / systemd · Streaming |

---

### Connect

Open to **founding / CTO / Head of Crypto &amp; Trading / Staff AI &amp; Systems roles**, strategic partnerships, and high-leverage builds.

- **LinkedIn:** [linkedin.com/in/arman-stepanyan-67412a146](https://www.linkedin.com/in/arman-stepanyan-67412a146)
- **Web:** [armstep.com](https://armstep.com/) · [flowtc.xyz](https://flowtc.xyz/) · [blackswanterminal.xyz](https://blackswanterminal.xyz/)
- **Location:** Yerevan, Armenia (UTC+4 · remote, B2B · EU/US overlap)
