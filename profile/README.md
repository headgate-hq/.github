<p align="center">
  <a href="https://github.com/headgate-hq/headgate"><img src="https://raw.githubusercontent.com/headgate-hq/.github/main/profile/banner.png" width="100%" alt="Headgate: argument-level provenance gateway for AI agents"></a>
</p>

**Stop prompt injection at the tool call.**

AI agents now read logs, tickets, and web pages, and then act on real infrastructure. That is also how they get hijacked: an instruction hidden in a log line looks exactly like legitimate work, and an allow-list cannot tell the difference.

**Headgate** sits between agents and the tools they call over MCP. For every action, it checks where each argument came from. Values from trusted sources go through. Values that came from content an attacker could have written need a human approval that is bound to that exact action and revalidated right before it runs.

### Headgate in 90 seconds

<!-- VIDEO: in the GitHub web editor, put the cursor on the empty line below, drag headgate-launch-v8-github.mp4 there, then delete this comment. -->

The film shows the planned design, with sound and English subtitles. There is no runnable release yet.

### Design principles

- **Provenance per argument.** Tools return opaque `ref:` handles, so the gateway knows the origin of every value it is asked to act on.
- **Planner and quarantine split.** The model that plans actions never reads untrusted text; a tool-less model extracts typed data from it.
- **Policies as code.** Cedar policies decide whether an action is allowed, denied, or needs approval.
- **Approvals that cannot be replayed.** Signed, single-use, bound to the action and its target state, and revalidated before execution.
- **Fail-closed and auditable.** When anything is uncertain, Headgate blocks, and every decision lands in a hash-chained, verifiable audit log.

### Status

Pre-alpha, designed in the open. The specification, threat model, and secure development plan are public from the first commit.

**Start here:** [headgate-hq/headgate](https://github.com/headgate-hq/headgate) · [Design overview](https://github.com/headgate-hq/headgate/blob/main/docs/en/overview.md) · [Threat model](https://github.com/headgate-hq/headgate/blob/main/docs/threat-model.md) · [Security policy](https://github.com/headgate-hq/headgate/blob/main/SECURITY.md)
