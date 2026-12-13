# BitBastard

**A local-first AI coding harness for developers who want to choose their model and control what it can change.**

[Workflow](#how-it-will-work) · [Model support](#model-support) · [Privacy](#privacy-and-permissions) · [Release status](#release-status)

> [!NOTE]
> **In development** · The first production release is still ahead. The command-line tools work today. The full coding workflow below is the release target.

## How it will work

Imagine fixing a bug that sends a customer two receipts when a request times out. You want the agent to find the cause, change as little as possible and show that the fix holds.

| Step | What you’ll see |
| :--- | :--- |
| **Set the goal** | Pin “Send one receipt per order” above the session. The current step stays visible as the agent works. |
| **Inspect the plan** | Ask the agent to trace the retry path. In Plan mode, it can investigate while your files stay untouched. |
| **Review the change** | Inspect the proposed edits, approve the ones you want and see which tests ran. |
| **Pick up tomorrow** | A short brief brings back the last decision, the test result and the next unresolved question. |

Spotted a second bug halfway through? Drop it in the **Parking Lot**. It stays with the project without sending the agent off on a different task.

## Model support

BitBastard connects to the software that runs your models. The goal is to let you keep your existing setup when you switch coding tools.

| Provider | Where it runs | Status |
| :--- | :--- | :--- |
| Ollama | Your machine | Model discovery and streaming implemented |
| LM Studio | Your machine | Planned for launch |
| llama.cpp | Your machine | Planned for launch |
| Ollama Cloud | Remote, opt-in | Client implemented. Credential setup is in progress. |

## Privacy and permissions

- **Local by default.** The background service listens on your machine. Cloud access requires explicit configuration.
- **A choice of session history.** Keep sessions locally or use incognito mode for an in-memory session.
- **Checks before sending.** The Ollama Cloud client screens outgoing text for common credentials and personal details. Pattern matching can miss sensitive information.
- **A record you can inspect.** The command-line tools can verify the integrity of the local audit log.

## Release status

**Available in the development build**

Manage sessions, capture ideas, check your environment and inspect audit records from the terminal.

**Next milestone**

Connect the agent loop to live model responses, including approvals, cancellation and recovery after an interruption.

**On the road to production**

Review file changes, run project checks and restore checkpoints. Work from a full-screen terminal or a shared desktop and web workspace.

---

**BitBastard** · Local-first coding. Stay in control.
