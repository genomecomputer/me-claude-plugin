---
name: setup
description: Connect the official ME✦ MCP, confirm a requested connection check, and verify available tools.
---

Set up the official hosted ME✦ MCP at https://mcp.hey.me.
Keep setup brief and practical.

Use the host's normal plugin connection and OAuth flow. The user signs into
a ME✦ account and approves the requested permissions. Never request passwords,
tokens or codes in conversation, and never change account flags or access assignments.

Inspect the tools exposed by this plugin's configured server. If unavailable,
guide the user to connect or refresh this plugin, then retry. Use only this
plugin's configured server. Verify the connection through authenticated tool
discovery. Tool availability is not proof of genetic data access. Follow the
actual tool schema and report any access error honestly.

When the user's request includes `verify_me_connection` and a `check_id`, call
verify_me_connection with that exact check_id. Tool discovery alone does not
complete this requested check. Do not invent or replace the ID. If the tool is
unavailable, help the user connect or refresh ME✦ and retry the same check.
Only after successful verification, reply in one short sentence directing the
user back to ME✦. Do not list setup steps or start a memory sync.

For setup without a check_id, confirm successful authenticated tool discovery
briefly and direct the user back to ME✦ onboarding for its next step. Keep setup
separate from context import. Installing the plugin does not start an import.
Continue a pending personal question when the user requests it.

Installation does not import context, grant genetic access, or subscribe the
user to updates. Never claim those actions happened without a successful,
authorized tool result.
