# Ratcheting Protocol

This repository follows the **Ratcheting** operating model. Every contribution must respect the progress already made and ensure that the baseline of quality and functionality never slips backward.

## ⚙️ The Core Rules

1.  **Never Backtrack**: If a feature works, it must stay working. Regressions are the only true failure.
2.  **Explicit Handoffs**: Every session should end with a clear summary of what was "ratcheted" (locked into place) and what remains "in flight."
3.  **Atomic Gains**: Make small, verifiable improvements. It is better to lock in one perfect line of code than ten lines of "maybe."
4.  **GitFlow Ratchet**: Follow GitFlow practices. Active work belongs in `main`. Stable states must be **tagged** with a version (e.g., `vYYYY.MM.DD-description`). The tag is the physical "click" of the ratchet.
5.  **Documentation is the Lock**: If it isn't documented in the repo or memory, the ratchet hasn't clicked.

## 🤝 Expectations for Agents

When you initialize in this environment:
- **Read the History**: Look at the last 3 commits to understand the current "click" of the ratchet.
- **Respect the Structure**: This repo is part of a segregated strategy. Do not leak concerns from other domains into this one.
- **Communicate the Click**: When you finish a task, explicitly state: *"Ratcheted [X] into [Repository Name]."*

## 🧬 Segregation & Ecosystem Context

This repo is part of the **Ummard Hub Ecosystem**. To maintain context and prevent drift:

1.  **Project-Specific Ground Truth**: All project-related notes, architectural decisions (ADRs), and agent-to-agent handoffs MUST reside in the project's own GitHub repository.
2.  **The Ecosystem Map**:
    - **Ummard Hub** (`ummardhub`): The central logic and household brain.
    - **Wall Control** (`ummard-wall-control`): Local peripheral automation (Raspberry Pi).
    - **PB Tracker** (`PB_LEGACY`): Specialized workout tracking (currently a standalone legacy instance, *not* integrated into the Ummard Hub core).
3.  **The Communication Point (MANAGER_NOTES.md)**: Use `MANAGER_NOTES.md` as the central handoff point. 
4.  **Context Anchoring**: Upon entering a project context, agents must first read the repository's notes to "sync" their short-term memory with the long-term project intent.

## 🤖 BMAD-Infused Agile Workflows

We use the **BMad Method (BMM)** to provide structured, expert-driven collaboration. The **Primary Agent** hosts the BMAD core and coordinates the workflow.

**Always look for the next click.**
