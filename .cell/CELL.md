# cell:ce.diary@1.0.0 — Pure Blood 0.0.26 Cloudflare Diary Capability

Exposes `ce://diary` as a standalone, append-only verbatim diary viewer and owner-editable capability over PQC `ce-scale`.

- Reads real daily folders (`YYYY-MM-DD`) from `~/dev/diary` without ever exposing raw signed Cloudflare URLs or tokens.
- `POST /api/diary/append` enforces fail-closed `Right.DiaryWrite` + `0600` owner write token (`~/.local/state/ce-diary/write.token`), rejects secrets fail-closed, appends via `~/dev/diary/bin/diary log`, and optionally syncs Cloudflare R2 via `~/dev/diary/bin/diary cloud`.
- Never deletes, truncates, or shortens prior verbatim words.
- Passkey locks enforced: `Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` -> `ce://approve`.
