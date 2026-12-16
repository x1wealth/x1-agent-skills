# X1 Family Office for Claude Code

The Claude marketplace installs `x1-agent-skills@x1-wealth` from `plugins/x1-family-office`. It adds three skills for K-1 review (`review-k1`), meeting follow-up (`record-meeting-outcomes`) and custom financial views (`build-with-x1`). Codex and Grok use the separate six-skill package in `plugins/x1-agent-skills`.

In Claude Code 2.1.154 or later, add the marketplace and install the plugin.

```text
/plugin marketplace add x1wealth/x1-agent-skills
/plugin install x1-agent-skills@x1-wealth
/reload-plugins
```

The plugin starts disabled. Review and enable it, run `/reload-plugins`, then select X1 in `/mcp` to sign in. Your account determines which records and tools you can use. The connector supplies `ask-household-record`, `handle-capital-call` and `prepare-meeting` where available.

See `compatibility.json` at the repository root for the local installation checks and the separate qualification of the signed release.
