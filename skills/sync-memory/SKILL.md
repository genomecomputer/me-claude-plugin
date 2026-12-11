---
name: sync-memory
description: Use when the user explicitly asks to sync accessible memory into ME or provides a memory-sync prompt from ME.
---

Start a memory import only when the user requests it. Installing or connecting
this plugin does not authorize an import.

1. Use the connected ME server. Call start_sync_runs, preserving any sync_id
   supplied in the user's ME prompt. If the server is unavailable, help the user
   connect it before attempting the import.
2. Follow the server's returned stage prompts and collection exclusions. Use
   only information actually accessible in this session. Never claim access to
   hidden conversations or memories, and never invent missing history.
3. Omit medication use and symptom details before transfer. Do not transfer raw
   conversation transcripts, credentials or unrelated third-party private data.
   Preserve the source's dates, uncertainty and evidence distinctions in the
   permitted material.
4. Transfer the prepared text with sync_extraction_run using the exact returned
   stage, part and sync identifiers. Follow the current server-pinned workflow;
   do not hardcode the number of stages or switch to a legacy workflow.
5. Keep acknowledged text unchanged on retries. Use read_export to resolve an
   uncertain acknowledgement. Continue only as the server directs, respecting
   Claude's approval controls throughout.
6. Keep the full extraction out of chat. Briefly confirm completion only when
   the server confirms full_sync_completed. If interrupted, explain that the
   import remains incomplete; do not claim that all source history was accessed.
