![BitBastard — Local-first AI coding harness. Your models. Your workflow. Your control.](docs/brand/readme/bitbastard.svg)

[Workflow](#workflow) · [Features](#features) · [Model support](#model-support) · [Privacy](#privacy) · [Roadmap](#roadmap)

## Keep your place as you code

BitBastard connects your terminal to a coding model running on your machine. Give a session a goal, explore a different approach in a separate branch, then pick up the original conversation where you left it.

> **Developer preview** · Live prompts work with Ollama. File editing, project search and command execution are still in development.

## Workflow

| | In the terminal | What you can do today |
| :---: | :--- | :--- |
| ![](docs/brand/readme/session.svg) | **Live sessions** | Pin a goal, follow the response as it streams and cancel a turn when you have what you need. |
| ![](docs/brand/readme/branch.svg) | **Conversation branches** | Fork a conversation at an earlier answer to compare approaches without losing the original thread. |
| ![](docs/brand/readme/park.svg) | **Parking Lot** | Capture a separate task for later without interrupting the current session. |
| ![](docs/brand/readme/shield.svg) | **Approval controls** | Choose when the agent should ask permission. Review recorded actions in the local audit log. |

### One bug, two approaches

A request times out and a customer gets two receipts. You suspect a retry, but a teammate thinks the job queue delivered the same event twice.

Start with the shared evidence, then **fork the session**. Explore retry behaviour in one branch and duplicate delivery in the other. Both branches keep the original context. Ask a side question without adding it to either history. Rewinding a conversation leaves your project files alone.

## Features

<details open>
<summary><strong>Available in the developer preview</strong></summary>

| | Feature | Capability |
| :---: | :--- | :--- |
| <img src="docs/brand/readme/session.svg" width="32" height="32" alt=""> | **Session management** | Pinned goals, local conversation history and resumable sessions |
| <img src="docs/brand/readme/live.svg" width="32" height="32" alt=""> | **Live interaction** | Streaming responses and cancellation |
| <img src="docs/brand/readme/branch.svg" width="32" height="32" alt=""> | **Conversation branching** | Explore alternative approaches and rewind conversation history |
| <img src="docs/brand/readme/question.svg" width="32" height="32" alt=""> | **Side questions** | Ask questions without adding them to the main conversation history |
| <img src="docs/brand/readme/park.svg" width="32" height="32" alt=""> | **Parking Lot** | Capture separate tasks without interrupting the current session |
| <img src="docs/brand/readme/connect.svg" width="32" height="32" alt=""> | **Model connectivity** | Local Ollama and opt-in Ollama Cloud |
| <img src="docs/brand/readme/privacy.svg" width="32" height="32" alt=""> | **Privacy controls** | Local-first operation and in-memory session storage in incognito mode |
| <img src="docs/brand/readme/cloud.svg" width="32" height="32" alt=""> | **Cloud safeguards** | Credential storage through the OS keyring and screening for common sensitive information |
| <img src="docs/brand/readme/shield.svg" width="32" height="32" alt=""> | **Approval controls** | Configurable permission prompts |
| <img src="docs/brand/readme/audit.svg" width="32" height="32" alt=""> | **Audit history** | Local action records and audit integrity checks |
| <img src="docs/brand/readme/diagnostics.svg" width="32" height="32" alt=""> | **System diagnostics** | Hardware and environment diagnostics |

</details>

<details>
<summary><strong>Planned features</strong></summary>

| | Feature | Status |
| :---: | :--- | :--- |
| <img src="docs/brand/readme/search.svg" width="32" height="32" alt=""> | Project search and file editing | In development |
| <img src="docs/brand/readme/checks.svg" width="32" height="32" alt=""> | Command execution and checks | In development |
| <img src="docs/brand/readme/restore.svg" width="32" height="32" alt=""> | File checkpoints and restoration | Planned |
| <img src="docs/brand/readme/engine.svg" width="32" height="32" alt=""> | LM Studio and llama.cpp | Planned for launch |
| <img src="docs/brand/readme/terminal.svg" width="32" height="32" alt=""> | Full-screen terminal interface | Planned |
| <img src="docs/brand/readme/memory.svg" width="32" height="32" alt=""> | Persistent project memory | Planned |
| <img src="docs/brand/readme/devices.svg" width="32" height="32" alt=""> | Desktop, web and mobile interfaces | Planned |

</details>

## Model support

Use a local model without a cloud subscription. If you opt into Ollama Cloud, BitBastard can retrieve your credentials from the operating system’s keyring.

| Provider | Runs on | Availability |
| :--- | :--- | :--- |
| **Ollama** | Your machine | Available in preview |
| **LM Studio** | Your machine | Planned for launch |
| **llama.cpp** | Your machine | Planned for launch |
| **Ollama Cloud** | Remote | Available by opt-in |

## Privacy

**Choose what persists.** Save sessions locally to return to them later, or use incognito mode to keep the session database in memory.

**Know what leaves your machine.** Local requests stay on your machine by default. Before sending text to Ollama Cloud, BitBastard screens it for common secrets and personal details. Automated checks can miss sensitive information.

**Inspect the record.** The terminal lets you review logged actions and check whether the audit history has been altered.

## Roadmap

| Stage | What to expect |
| :--- | :--- |
| **Now** | Streaming conversations, session history, side questions, cancellation and hardware diagnostics. |
| **Next** | Search a project, review edits, run checks and restore file checkpoints. Add LM Studio and llama.cpp support. |
| **Later** | A full-screen terminal, desktop and web workspaces, project memory and a mobile companion. |
