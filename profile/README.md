<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="headgate-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="headgate-horizontal-light.svg">
    <img src="headgate-horizontal-light.svg" alt="Headgate" width="360">
  </picture>
</p>

<p align="center"><strong>Argument-level provenance gateway for AI agents.</strong></p>

AI agents now read logs, tickets, and web pages, and then act on real infrastructure. That is also how they get hijacked: an instruction hidden in a log line looks exactly like legitimate work, and an allow-list cannot tell the difference.

**Headgate** sits between agents and the tools they call over MCP. For every action, it checks where each argument came from. Values from trusted sources go through. Values that originated in content an attacker could have written require a human approval that is bound to that exact action and revalidated immediately before it runs.

### Design principles

| Principle | What it means in Headgate |
|---|---|
| Provenance per argument | Tools return opaque `ref:` handles, so the gateway knows the origin of every value it is asked to act on. |
| Planner and quarantine split | The model that plans actions never reads untrusted text; a tool-less model extracts typed data from it. |
| Policies as code | Cedar policies decide whether an action is allowed, denied, or requires approval. |
| Approvals that cannot be replayed | Signed, single-use, bound to the action and its target state, and revalidated before execution. |
| Fail-closed and auditable | When anything is uncertain, Headgate blocks. Every decision lands in a hash-chained, verifiable audit log. |

### Status

Headgate is pre-alpha and designed in the open. The specification, threat model, and secure development plan are public from the first commit.

Start at **[headgate-hq/headgate](https://github.com/headgate-hq/headgate)**.
