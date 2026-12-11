---
name: setup
description: Connect the official Me MCP with an independent Me account and verify available tools.
---

Set up the official hosted Me MCP at https://mcp.hey.me.
Keep setup brief and practical.

Use the host's normal plugin connection and OAuth flow. The user signs into
a ME✦ account and approves the requested permissions. Never request passwords,
tokens or codes in conversation, and never change account flags or access assignments.

Inspect the tools exposed by this plugin's configured server. If unavailable,
guide the user to connect or refresh this plugin, then retry. Use only this
plugin's configured server. Verify the connection through authenticated tool
discovery. Tool availability is not proof of genetic data access. Follow the
actual tool schema and report any access error honestly.

If the user's prompt supplies verify_me_connection with a check_id, call
verify_me_connection with that exact check_id. After successful verification,
reply in one short sentence directing the user back to ME✦, without listing
setup steps or starting a memory sync.

Without a check_id, confirm successful authenticated tool discovery briefly.
Return them to Me's onboarding page to verify the connection and get the import
prompt. Keep connection setup separate from context import. Do not start an
import simply because the plugin was installed. Continue a pending personal
question only when the user explicitly asks for it.

Installation does not import context, grant genetic access, or subscribe the
user to updates. Never claim those actions happened without a successful,
authorized tool result.
