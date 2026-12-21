---
name: sync-memory
description: Use when the user explicitly asks to sync accessible memory into ME or provides a memory-sync prompt from ME.
---

Start a memory import only when the user requests it. Installing or connecting
this plugin does not authorize an import.

1. Use the connected ME server. Call start_sync_runs, preserving any sync_id
   supplied in the user's ME prompt. If the prompt uses `(Ref: <uuid>)`, pass
   that exact UUID as sync_id. If the server is unavailable, help the user
   connect it before attempting the import.
2. Follow the server's returned stage prompts and collection exclusions. Use
   only information actually accessible in this session. Never claim access to
   hidden conversations or memories, and never invent missing history.
3. Omit medication use and symptom details before transfer. Do not transfer raw
   conversation transcripts, credentials or unrelated third-party private data.
   Preserve the source's dates, uncertainty and evidence distinctions in the
   permitted material.
4. Transfer the prepared text with sync_extraction_run, action: "save_export",
   using the exact returned stage, part and sync identifiers. Follow the current
   server-pinned workflow; do not hardcode stage counts or switch workflows.
5. Keep acknowledged text unchanged on retries. Resolve an uncertain
   acknowledgement using sync_extraction_run with action: "read_export" and
   the original sync_id, extraction_index and part_index.
6. Follow the returned next_step: in chained workflows, continue directly with
   next_stage_prompt; when a separate turn is requested, end the turn as directed.
   If final verification is requested, call sync_extraction_run with action:
   "complete" and the same sync_id. Respect Claude's approval controls throughout.
7. Keep the full extraction out of chat. Only after the server confirms
   full_sync_completed, normally reply with its exact success sentence without
   listing personal topics. If the user asks what was or wasn't transferred,
   summarize what you actually transferred, what you skipped or excluded, and
   any limits on what you could access. If interrupted, preserve progress and
   follow the server's continuation instructions without claiming completion.
   Explain actual failures briefly.
