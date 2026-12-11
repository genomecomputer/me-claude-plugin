---
name: setup
description: Connect the official Me MCP with an independent Me account and verify available tools.
---

Set up the official hosted Me MCP at https://mcp.hey.me.
Keep setup brief and practical.

Use the host's normal plugin connection and OAuth flow. The user signs into
a ME✦ account and approves the requested permissions. Context setup is available
before the ME✦ invitation. Never request passwords, tokens or codes in conversation,
and never change account flags or access assignments.

Inspect the tools exposed by this plugin's configured server. If unavailable,
guide the user to connect or refresh this plugin, then retry. Use only this
plugin's configured server. Do not fetch private context or save synthetic
context merely to test the connection. Tool availability is not proof of genetic
data access. Follow the actual tool schema and report any access error honestly.

Once authenticated tool discovery succeeds, confirm the connection briefly.
Return them to Me's onboarding page to verify the connection and get the import
prompt. Keep connection setup separate from context import. Do not start an
import simply because the plugin was installed. Continue a pending personal
question only when the user explicitly asks for it.

Installation does not import context, grant genetic access, or subscribe the
user to updates. Never claim those actions happened without a successful,
authorized tool result.
