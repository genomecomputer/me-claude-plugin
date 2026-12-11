---
name: sync-memory
description: Use when the user explicitly asks to sync accessible memory into ME✦ or provides a memory-sync prompt from ME✦.
---

Start a memory import only when the user requests it. Installing or connecting
this plugin does not authorize an import.

1. Use the connected ME✦ server. The onboarding prompt may contain
   `(Ref: <uuid>)`; pass that exact UUID as sync_id to start_sync_runs. Preserve
   an explicitly supplied sync_id in the same way. If both are present and
   disagree, resolve the conflict before starting; do not choose or invent an
   ID. If the server is unavailable, help the user connect it before importing.
2. Follow the server's returned stage prompts and collection exclusions. Use
   only information actually accessible in this session. Before writing each
   stage, actively search permitted older Claude conversations, including prior
   months and years when available, using the conversation-search tools exposed
   by the host. Retrieve original accounts, quotations and known dates relevant
   to that stage instead of reusing a top-level memory summary. If history
   retrieval is unavailable, use accessible sources honestly. Never claim access
   to hidden conversations or invent missing history. Follow the returned stage
   structure and preserve source and uncertainty distinctions.
3. Omit medication use and symptom details before transfer. Do not transfer raw
   conversation transcripts, credentials or unrelated third-party private data.
   Preserve the source's dates, uncertainty and evidence distinctions in the
   permitted material.
4. Transfer the prepared text with sync_extraction_run, action: "save_export",
   using the returned sync_id, extraction_index and next_part_index as part_index.
   Include submission_part_count on every save. Split only when needed to meet
   the server's per-part byte limit, preserving every character and separator.
   Follow the pinned workflow; do not hardcode stage counts or use sync_memory.
5. Keep acknowledged text unchanged on retries. To recover an uncertain
   acknowledgement, call sync_extraction_run with action: "read_export" and
   the original sync_id, extraction_index and part_index. read_export is an
   action of sync_extraction_run, not a separate tool.
6. In a chained workflow, continue directly through each returned stage_prompt
   or next_stage_prompt, respecting Claude's approval controls. If the server
   instead instructs a separate turn, end the turn as directed. If it requests
   final verification, call sync_extraction_run with action: "complete" and the
   same sync_id. Do not assume that saving the last stage proves completion.
7. Keep the full extraction out of chat. Only when full_sync_completed is true,
   reply with the server's exact confirmed success sentence and nothing else.
   Do not list personal topics, memories or excluded/skipped details. If a turn
   ends early, preserve the saved progress and follow the server's continuation
   instructions without claiming completion or inventing a scheduled follow-up.
   Explain actual failures briefly and give the next action.
