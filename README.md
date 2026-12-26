# Arman Stepanyan

**I build agent infrastructure for engineering teams that need to ship reliably.**

I’m a two-time CTO and founder who’s led engineering teams of up to **50**. I built **Virelia** to run and inspect multiple agents from one workspace, and **BlackSwan Terminal** to give them structured access to market data. My day-to-day work includes writing custom skills, designing tool harnesses, and building the loops that test changes and recover interrupted runs.

[**Talk to me about an AI systems role**](https://www.linkedin.com/in/arman-stepanyan-67412a146) · [Explore my agent workbench](#inside-my-agent-workbench) · [See what I’ve shipped](#selected-work)

![An illustrated workbench with a loop joining four illuminated checkpoints](assets/agent-workbench.jpg)

## Inside my agent workbench

**Pick a situation and see how I handle it.** I use Claude Code and Codex inside project-specific harnesses, configure existing skills for the repo, and author my own when a workflow needs consistent judgment and checks.

<details>
<summary><strong>The agent says the patch is done</strong> · See the verification loop</summary>

I give the agent a small scope, an acceptance check, and a place to work. The loop is **inspect → change → verify → review**. A failing check goes back into the next attempt with its actual output. I use a separate review pass for risky changes and stop when the checks pass or the evidence calls for a human decision.

I look for the diff, the checks that ran, any failures, and what still needs a decision. [See the full runbook](agent-workbench.md#the-verification-loop)

</details>

<details>
<summary><strong>The same task keeps coming back</strong> · See how I write a skill</summary>

I start with an existing skill when it fits. For my own skills, I write a clear trigger, the repo context and inputs, permitted tools, a short procedure, and a definition of done. Examples cover both the expected result and an ambiguous case. I keep those instructions in version control and pull stable steps into scripts so the agent can call them consistently.

I look for a workflow another engineer can rerun from its inputs. [Read a sample skill](agent-workbench.md#sample-skill-for-release-review)

</details>

<details>
<summary><strong>A long-running job drops halfway through</strong> · See how I make it resumable</summary>

I keep long-running work in a queue with explicit stages, bounded retries, and durable receipts. A resumed worker checks the receipt before repeating a unit of work. I reserve the agent for decisions that need judgment, such as an ambiguous result or a verification failure.

I look for a clear answer to what finished, what can retry, and what needs attention. [Walk through a restart](agent-workbench.md#what-happens-after-a-restart)

</details>

## Selected work

### Virelia · An operating surface for multiple agents

I built a workspace that brings Claude Code, Codex, local models, and cloud APIs into one place. It exposes tool activity, Git diffs, and resumable sessions. Local tool loops have a step limit, with approval for writes and commands. [Explore the repo](https://github.com/armansw/virelia)

### BlackSwan Terminal · Market research agents can query

I built a perpetual-futures research platform covering roughly 1,300 instruments across Binance, Bybit, and Hyperliquid. Its 29 MCP analytics tools give agents structured access to market data. The Strategy Lab separates research from held-out evaluation. [Visit BlackSwan Terminal](https://blackswanterminal.xyz/)

### FlowTC · Execution across fragmented markets

I built an OTC exchange that aggregates order books across venues, locks a quote, and supports escrow and automatic hedging. [Visit FlowTC](https://flowtc.xyz/)

<details>
<summary><strong>Explore more engineering work</strong> · Inference, numerical software, and security tooling</summary>

- **Local model inference.** Memory-constrained experiments with Triton kernels and a tiered VRAM, RAM, and NVMe runtime. [Read the inference repo](https://github.com/armansw/frontier-6gb-uncensored)
- **Spyline.** Weighted B-spline fitting in Rust, with a self-contained solver and numerical parity checks against a Java reference. [Read the numerical code](https://github.com/armansw/Spyline)
- **Code Guardian.** A TypeScript service that streams large Trivy reports under a hard memory limit. The repo includes a stress-test harness. [Read the service code](https://github.com/armansw/oxsecurity-home-assignment)
- **ReelRuby.** A streaming platform where resumable processing, asset verification, and multilingual publishing are part of the product.

</details>

<details>
<summary><strong>Experience and education</strong> · Leadership, infrastructure, and research</summary>

- **Wolfe Worldwide, CTO / Lead Architect.** Led engineering teams of up to 50, introduced code-review and unit-test release gates, and moved engineering workflows to Claude Code.
- **Dokdo UAB, CTO / Lead Architect.** Launched Solar Cards and Solar Mobile Wallet and integrated payment, wallet, and exchange providers.
- **Serenity Shield, Full Stack & Blockchain Team Lead.** Built a cross-chain bridge as an idempotent, event-sourced state machine.
- **Moscow Institute of Physics and Technology.** M.S. and B.S. in Computer Science.

</details>

## Let’s talk

I’m open to CTO, founding engineer, and staff-level AI systems roles. If you’re hiring, send me the system you need to build or the workflow your team needs to trust. I’m based in Yerevan and work remotely with European and US teams.

[Message me on LinkedIn](https://www.linkedin.com/in/arman-stepanyan-67412a146) · [Visit my website](https://armstep.com/)
