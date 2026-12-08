# Collaboration workflow
1. Read portal, AGENTS, context, philosophy, decisions, slide spec, quality and changelog; inspect attached PPT and both HTML sources. Report accessed files and discrepancies.
2. Pull current main, create a branch, identify slide by stable ID and actual title, not page number alone. Check other contributors' changes.
3. For substantive changes explain objective, alternatives, impact, recommendation and proposed content; obtain approval. Do not edit during onboarding.
4. Update PPT including notes, both HTML pages, slide spec, decision log and changelog. Preserve unrelated design and content. Use common version and include evidence. If unable to edit binary or write GitHub, provide exact patch and editable deliverable; label pending. No incomplete release.
5. Open PR for human review; reconcile conflicts, verify tests and deployment before declaring release. Owner may manually upload PPT; record any interim mismatch explicitly. Branch protection and CI enforcement are recommended, not verified configured.
6. At session end record changed files, commit/PR, tests, blockers and next steps. Never overwrite main or send real emails without authorization.