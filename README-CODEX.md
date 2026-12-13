# Setup and handoff

Copy AGENTS.md, CODEX_START.md and README-CODEX.md plus docs/*.md into the root of your local fork. Merge with existing files if names collide; never overwrite upstream README or existing agent instructions blindly. Open that folder in Codex and submit the contents of CODEX_START.md (or ask Codex to read it and execute milestone 0).

The original repository is https://github.com/evilmartians/oklch-picker . Node is build tooling, not a production server. Use the actual package manager and scripts found in the checkout. After baseline audit, run the verified dev command and open the URL printed by Vite. Production deployment consists of the verified static build output; no deployment is requested yet.

Documents are a requirements handoff, not implemented code. No repository was cloned or tested when creating this package. The proposed schema and module boundaries must be reconciled with the actual upstream architecture.
