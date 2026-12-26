# How I build agent workflows

[Back to my profile](README.md)

My harness is the environment around the model. It sets the working context, tool access, run limits, and the evidence the agent must produce. A skill is a reusable procedure inside that harness. I configure both before I hand an agent a task that might touch shared work.

## The verification loop

```mermaid
flowchart TD
    A["Define scope and acceptance checks"] --> B["Load repo context and relevant skills"]
    B --> C["Make a bounded change"]
    C --> D{"Checks pass?"}
    D -->|No, retries remain| E["Read failure evidence and revise"]
    E --> C
    D -->|Yes| F["Review diff and record evidence"]
    D -->|No, budget spent| G["Hand off with failure details"]
    F --> H["Approve and ship"]
```

1. **Scope.** Give the implementer the relevant files, acceptance criteria, and the decisions it may make. For parallel work, split ownership so agents can work independently.
2. **Execute.** Give the agent access to the tools it needs. Use isolated branches or worktrees for changes. Put approval in front of consequential actions.
3. **Verify.** Run the smallest check that can disprove the change, then the checks the project expects. Give reviewers the actual diff and command output.
4. **Stop or resume.** Bound the number of attempts. Persist the last verified state and identify the blocker if the loop cannot proceed.

## Sample skill for release review

This is an illustrative skill showing the format I use. It runs against the repository’s existing checks and release rules.

```markdown
---
name: review-release-candidate
description: Use when a pull request is proposed for release and needs an evidence-based readiness review.
---

Inputs: pull request, base revision, acceptance criteria, repository test commands.

1. Read repository instructions and inspect the diff against the base revision.
2. Map the changed behavior to the acceptance criteria and identify missing coverage.
3. Run the documented checks. Record failures, skipped checks, and their reasons.
4. Return a verdict with file references and the evidence. Escalate any release
   decision the repository reserves for a maintainer.

Done when the review lists what passed, what failed, and who owns any next decision.
```

I try a skill against a passing case, a failing case, and a request where it should stay out of the way. If a command must always behave the same way, I put it in a script and have the skill call it.

## What happens after a restart

Consider a media publishing job with three stages: render, upload, and verify. The receipt records which input was processed and the verified output key.

<details>
<summary><strong>Try the case where upload finished but the worker lost its response</strong></summary>

On restart, the worker looks up the expected object key and checks its digest and size. If they match, it records the receipt and moves on to publication. If they differ, the job stays in verification with the mismatch attached for review.

</details>

<details>
<summary><strong>Try the case where a verified unit already has a receipt</strong></summary>

The worker matches the receipt to the current inputs and checks the referenced output. If both match, it skips rendering. If the inputs changed, it treats the new inputs as a new unit of work.

</details>

## Where to see it in practice

[Virelia](https://github.com/armansw/virelia) puts the harness in front of the operator, with visible tool activity, approvals, and resumable CLI sessions. [BlackSwan Terminal](https://blackswanterminal.xyz/) is the counterpart on the tool side, where agents can call structured market-data operations over MCP.

[Back to my profile](README.md) · [Ask me about the work on LinkedIn](https://www.linkedin.com/in/arman-stepanyan-67412a146)
