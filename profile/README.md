<p align="center">
  <a href="https://github.com/headgate-hq/headgate/blob/main/docs/es/especificacion.md"><img src="tab-spec.svg" alt="Specification (Spanish)"></a>
  <a href="https://github.com/headgate-hq/headgate/blob/main/docs/threat-model.md"><img src="tab-threat.svg" alt="Threat model"></a>
  <a href="https://github.com/headgate-hq/headgate/tree/main/docs/adr"><img src="tab-adr.svg" alt="Architecture decision records"></a>
  <a href="https://github.com/headgate-hq/headgate/blob/main/SECURITY.md"><img src="tab-security.svg" alt="Security policy"></a>
  <a href="https://github.com/headgate-hq/headgate/blob/main/GOVERNANCE.md"><img src="tab-governance.svg" alt="Governance"></a>
</p>

<p align="center">
  <a href="https://github.com/headgate-hq/headgate"><img src="headgate-profile.svg" width="100%" alt="Headgate: know where every argument came from. An open-source gateway between AI agents and the tools they call over MCP, pre-alpha. The full content of this card is available as text in the section below."></a>
</p>

<details>
<summary><b>Read this page as text</b></summary>

## Headgate

**Argument-level provenance gateway for AI agents.**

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

</details>
