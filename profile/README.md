<p align="center">
  <a href="https://github.com/headgate-hq/headgate"><img src="headgate-profile.svg" alt="Headgate: know where every argument came from. An open-source gateway between AI agents and the tools they call over MCP. A trusted reference passes the gate and is allowed; a reference from a log line stops at the gate and needs a human approval." width="100%"></a>
</p>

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
