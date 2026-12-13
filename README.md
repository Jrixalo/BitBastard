![BitBastard — Local-first AI coding harness. Your models. Your workflow. Your control.](docs/brand/readme/bitbastard.svg)

<p align="center">
  <a href="#bb-workflow">Workflow</a> &nbsp; · &nbsp; <a href="#bb-comparison">Comparison</a> &nbsp; · &nbsp; <a href="#bb-features">Features</a> &nbsp; · &nbsp; <a href="#bb-models">Models</a> &nbsp; · &nbsp; <a href="#bb-privacy">Privacy</a> &nbsp; · &nbsp; <a href="#bb-roadmap">Roadmap</a>
</p>

# Fork the conversation. Keep the goal.

**BitBastard is a local-first AI coding harness for your terminal.** Run a model through Ollama, explore competing ideas from the same starting point and keep a record of what the agent did. No cloud subscription required for local use.

> **Developer preview** · Live conversations, approvals and session history work today. Project search, file edits and command execution are still in development.

<a name="bb-workflow"></a>

## <img src="docs/brand/readme/goal.svg" alt="" width="32" height="32" align="absmiddle"> Workflow

### One bug. Two suspects. No starting over.

A customer gets two receipts for one order. You suspect a retry. Your teammate suspects the queue delivered the same event twice. Put the evidence in one session and **branch at the point where you disagree**.

![A pinned goal to stop duplicate emails branches into checking retry logic and tracing queue delivery. A separate idea to improve logging goes into the Parking Lot.](docs/brand/readme/workflow.svg)

| | When you want to… | Use |
| :---: | :--- | :--- |
| <img src="docs/brand/readme/branch.svg" alt="" width="30" height="30" align="absmiddle"> | Explore a different theory | **Fork** from an earlier answer. Both paths keep the evidence you started with. |
| <img src="docs/brand/readme/question.svg" alt="" width="30" height="30" align="absmiddle"> | Clarify a detail | **Side questions** keep a quick detour out of the main conversation history. |
| <img src="docs/brand/readme/park.svg" alt="" width="30" height="30" align="absmiddle"> | Save an unrelated task | **Parking Lot** captures the idea without steering the model away from the bug. |
| <img src="docs/brand/readme/restore.svg" alt="" width="30" height="30" align="absmiddle"> | Back out of a dead end | **Rewind** the conversation. Your project files stay untouched. |

<a name="bb-comparison"></a>

## <img src="docs/brand/readme/compare.svg" alt="" width="32" height="32" align="absmiddle"> Comparison

### Where BitBastard stands out

**A direct path to your local model, a separate place for unfinished ideas and an audit log you can verify yourself.** All three live in the same terminal workflow.

| | Harness | What it offers | The BitBastard difference |
| :---: | :--- | :--- | :--- |
| <img src="docs/brand/readme/local.svg" alt="" width="30" height="30" align="absmiddle"> | **[Cursor](https://cursor.com/data-use)** | Cursor routes AI requests through its backend for final prompt assembly, even with your own API key. | With local Ollama, prompts go straight to the model server on your machine. |
| <img src="docs/brand/readme/branch.svg" alt="" width="30" height="30" align="absmiddle"> | **[Claude Code](https://code.claude.com/docs/en/how-claude-code-works)** | You can fork sessions and ask [side questions](https://code.claude.com/docs/en/interactive-mode) outside the main history. | BitBastard pairs both with a Parking Lot for work you want to save without asking the model anything. |
| <img src="docs/brand/readme/audit.svg" alt="" width="30" height="30" align="absmiddle"> | **[Codex CLI](https://developers.openai.com/codex/cli/reference/)** | Local model options include Ollama and LM Studio. | BitBastard pairs local Ollama sessions with a built-in integrity check for its audit log. LM Studio support is still ahead. |
| <img src="docs/brand/readme/models.svg" alt="" width="30" height="30" align="absmiddle"> | **[OpenCode](https://opencode.ai/docs/models/)** | Automatically discovers local models from Ollama, LM Studio and vLLM. | BitBastard supports fewer providers today. Its terminal includes hardware diagnostics and a choice of saved or in-memory sessions. |

*Harness names link to official documentation. The table highlights selected workflows. Other tools may share these features.*

<a name="bb-features"></a>

## <img src="docs/brand/readme/catalogue.svg" alt="" width="32" height="32" align="absmiddle"> Features

<details>
<summary><strong>Explore all 11 preview features</strong></summary>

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
<summary><strong>Explore 7 planned features</strong></summary>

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

<a name="bb-models"></a>

## <img src="docs/brand/readme/models.svg" alt="" width="32" height="32" align="absmiddle"> Models

**Bring the model you already run.** Your inference app handles model downloads, loading and GPU allocation. BitBastard handles the conversation, permissions and session history.

| | Provider | Connection | Availability |
| :---: | :--- | :--- | :--- |
| <img src="docs/brand/readme/local.svg" alt="" width="30" height="30" align="absmiddle"> | **Ollama** | Local server | Developer preview |
| <img src="docs/brand/readme/studio.svg" alt="" width="30" height="30" align="absmiddle"> | **LM Studio** | Local server | Planned for launch |
| <img src="docs/brand/readme/server.svg" alt="" width="30" height="30" align="absmiddle"> | **llama.cpp** | Local server | Planned for launch |
| <img src="docs/brand/readme/remote.svg" alt="" width="30" height="30" align="absmiddle"> | **Ollama Cloud** | Remote | Opt-in preview |

<a name="bb-privacy"></a>

## <img src="docs/brand/readme/fingerprint.svg" alt="" width="32" height="32" align="absmiddle"> Privacy and control

| | Your choice | What happens |
| :---: | :--- | :--- |
| <img src="docs/brand/readme/privacy.svg" alt="" width="30" height="30" align="absmiddle"> | **Keep it local** | Use the local model server and save your sessions on your machine. Incognito mode keeps the session database in memory. |
| <img src="docs/brand/readme/cloud.svg" alt="" width="30" height="30" align="absmiddle"> | **Connect to the cloud** | BitBastard can retrieve your key from the OS keyring. It screens outbound cloud text for common secrets and personal details. Automated checks can miss sensitive information. |
| <img src="docs/brand/readme/shield.svg" alt="" width="30" height="30" align="absmiddle"> | **Set boundaries** | Choose when the agent asks for approval. Cancel a running response from the terminal. |
| <img src="docs/brand/readme/audit.svg" alt="" width="30" height="30" align="absmiddle"> | **Verify the record** | Inspect recorded actions and check the links between audit entries for signs of tampering. |

<a name="bb-roadmap"></a>

## <img src="docs/brand/readme/route.svg" alt="" width="32" height="32" align="absmiddle"> Roadmap

| | Milestone | What it brings |
| :---: | :--- | :--- |
| <img src="docs/brand/readme/session.svg" alt="" width="30" height="30" align="absmiddle"> | **Now** | Streaming conversations, branching, cancellation, side questions and approval prompts. |
| <img src="docs/brand/readme/checks.svg" alt="" width="30" height="30" align="absmiddle"> | **Next** | Search a project, review edits, run checks and restore file checkpoints. |
| <img src="docs/brand/readme/devices.svg" alt="" width="30" height="30" align="absmiddle"> | **Beyond the CLI** | A full-screen terminal, desktop and web workspaces, project memory and a mobile companion. |

---

<p align="center"><strong>BitBastard</strong> &nbsp; · &nbsp; Local-first coding. Stay in control.</p>
