<img width="1920" height="1080" alt="Screenshot (367)" src="https://github.com/user-attachments/assets/e216c4dd-b7a2-4884-bff8-69fbe714ea5b" />
<img width="1920" height="1080" alt="Screenshot (366)" src="https://github.com/user-attachments/assets/234c3eaa-81c5-4cb4-ae6d-6ab3793d2d07" />
# Paladin

**A firewall between you and your AI agents.**

Paladin is a standalone, terminal-based safety layer that sits between a user and AI agents (such as Kiro CLI) that have direct access to files and sensitive data. Every instruction is checked *before* the agent acts on it, so a misunderstood or malicious command is stopped instead of executed.

---

## The Problem

Terminal-based AI agents are powerful because they can read, write and delete files and run commands directly on your machine. That same access is what makes them risky:

- **Misinterpretation.** Natural language is ambiguous. A request like *"delete the old backup files"* can be read far more broadly than intended, and since the agent already has access to the files, it can simply carry it out.
- **Access to sensitive data.** Agents work with confidential information the user gives them directly or indirectly (source code, credentials, personal files), and nothing independent checks how that access is used.
- **Self-policing agents.** Built-in confirmation prompts are generally simple and sit inside the agent itself. There is no independent layer that asks: *does what the agent is about to do actually match what the user meant?*

## The Solution

Paladin intercepts each prompt on its way to the agent and runs it through a **three-tier filtering pipeline**. Safe prompts pass through, dangerous ones are blocked, and anything uncertain is escalated to the user for a decision.

Paladin runs as **its own terminal tool** (it can be launched from `cmd`), so it is not embedded in or tied to any single agent. Think of it as `sudo` for AI agents: a trust layer that makes sure actions stay aligned with user intent before anything irreversible happens.

---

## How It Works

```
User prompt
    │
    ▼
┌──────────────────────────┐
│ Tier 1: Malicious flag   │──► Blocked
└──────────────────────────┘
    │
    ▼
┌──────────────────────────┐
│ Tier 2: Vector alignment │  (filters out most prompts)
└──────────────────────────┘
    │
    ▼
┌──────────────────────────┐
│ Tier 3: LLM judgment     │
└──────────────────────────┘
    │
    ├──► Safe       ──► Passed to the AI agent (e.g. Kiro CLI)
    ├──► Malicious  ──► Blocked, user alerted
    └──► Grey zone  ──► Human approval (approve / deny)
```

### Tier 1: Malicious-prompt flagging
A fast first check that flags prompts that are clearly malicious, so obvious threats never reach the later, more expensive stages.

### Tier 2: Vector alignment check
The prompt is converted to a vector and compared (via dot product) against reference directions to measure how well it aligns with legitimate, non-malicious intent. This tier is cheap and filters out the large majority of prompts, but on its own it is not fully accurate, because semantically similar prompts can carry very different intent (for example, deleting one test file versus deleting a whole project).

### Tier 3: LLM judgment
Prompts that Tier 2 cannot resolve confidently are passed to an LLM, which makes the final call by reasoning about the request in context. Because it only sees the hard cases, the cost and latency of the LLM stay low while overall accuracy stays high.

### Human-in-the-loop for the grey zone
Some prompts cannot be confidently classified as safe or malicious. Instead of forcing a binary decision, Paladin sends these to the user for approval. The approval screen shows the original prompt, the action the agent intends to take, and why it was flagged, with simple **Approve** and **Deny** actions.

---

## Key Features

- **Agent-agnostic.** Runs as a standalone terminal tool rather than being built into one specific agent.
- **Layered defence.** Cheap checks run first and the LLM runs last, balancing speed, cost and accuracy.
- **Handles uncertainty.** Ambiguous prompts are escalated to a human instead of being auto-allowed or auto-blocked.
- **Transparent decisions.** Every flagged prompt comes with a reason, so the user can make an informed choice.
- **Frontend dashboard.** A UI for reviewing flagged prompts and approving or denying grey-zone requests.

---

## Getting Started

> Fill in the details below to match your implementation.

```bash
# Clone the repository
git clone <your-repo-url>
cd paladin

# Install dependencies
<install command>

# Run Paladin from the terminal
<run command>
```

## Tech Stack

> Replace with your actual stack.

- **Frontend:** React, Tailwind CSS
- **Backend / CLI:** `<language / framework>`
- **Tier 2:** `<embedding model / library>`
- **Tier 3:** `<LLM provider / model>`

## Team

> Add team members here.

---

## Future Work

- Track session-level context so gradual, multi-step escalation across several prompts can be detected, not just single prompts.
- Inspect untrusted content the agent reads (files, web pages, tool output) for hidden instructions, not only the user's own prompt.
- Audit log of past approvals and denials for accountability.
