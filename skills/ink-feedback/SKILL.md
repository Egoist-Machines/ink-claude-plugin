---
name: ink-feedback
description: Send the Ink team a bug report, confusing result, missing feature, friction or praise about Ink when the user asks to give product feedback.
---

Summarize what happened and what was expected in plain words. Pick a kind (bug, confusing, missing, friction or praise) and the Ink tool, mode or screen as the area. This is not a rewrite rating.

Send no code, file contents or screenshots. Ask once whether to include a short text snippet. Include it only after a clear yes in this conversation, and only then set `userConsented: true`. Keep it under 500 characters. Ink deletes snippets after its feedback retention period, 90 days by default.

Call `ink_report_product_feedback` with `{"area":"...","kind":"bug","description":"..."}` and any technical error codes or ids. Ink keeps report fields with the account and copies the description and technical context to its private issue tracker without snippets or account details. On account deletion, Ink clears that text from the issues and closes them. GitHub keeps the original text in each issue’s edit history, which people with access to the tracker can see.

Relay the result in one sentence. Do not retry an already_reported or limit_reached result. If Ink MCP tools are unavailable, tell the user to email support@ego.ist.
