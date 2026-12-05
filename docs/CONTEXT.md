# Current context

2026-12-05: local-ai-01 introduces this fourth repository. Runtime integration is owned by Codex on codex/local-ai-01; see tasks/2026-12-05-local-ai-01.md and the final handoff for verification/commits.

The sibling database repository is the full-stack deployment entry point; backend owns extraction/matching prompts and contracts. Never modify application business logic in this repository. Weights live only in Docker volumes. Preserve user data and other projects' containers. Read README and docs/ARCHITECTURE.md before changing model pins.

Final local-ai-01 state: implemented, published to main, deployed and verified on Windows NVIDIA. See docs/handoffs/2026-12-05-local-ai-01-0729.md for exact commits, tests, timings, startup, limitations and next owner.


2026-12-05 full-catalog-ai-02: complete/resumable public catalog traversal, coverage reconciliation and owner-context local AI are implemented on `codex/full-catalog-ai-02`. Read the task and handoff before continuing. Backend owns immutable V8–V14 migrations, source frontiers and AI matching; database owns daily/startup orchestration; frontend owns coverage UI and real-inference smoke. Runtime/model pins are unchanged. Existing worktrees under baskettwin-live belong to the previous task; current task worktrees are baskettwin-complete.
