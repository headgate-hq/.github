<p align="center">
  <img src="banner.png" alt="Headgate — argument-level provenance gateway for AI agents" width="720">
</p>

AI agents can now read logs, tickets, and web pages and then act on your infrastructure. That is also how they get hijacked: an instruction hidden in a log line looks exactly like real work.

**Headgate** sits between agents and the tools they call (MCP). For every action it checks **where each argument came from**: values from trusted sources pass, values that came from content an attacker could have written need a human approval bound to that exact action, revalidated right before it runs.

| | |
|---|---|
| 🧭 **Provenance per argument** | Opaque `ref:` handles track the origin of every value. |
| 🧱 **Planner / quarantine split** | The planning model never reads untrusted text. |
| 📜 **Policies as code** | Cedar decides allow, deny, or require approval. |
| ✅ **Approvals that can't be replayed** | Signed, single-use, bound to the action, revalidated. |
| 🔒 **Fail-closed and auditable** | Hash-chained, verifiable audit log. |

**Status:** pre-alpha, designed in the open. Start at [headgate-hq/headgate](https://github.com/headgate-hq/headgate).
