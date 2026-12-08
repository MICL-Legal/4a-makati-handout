# Mandatory curriculum synchronization / 教材同步規範

Applies to every human and AI contributor, including Codex, Claude Code and other tools, throughout this repository.

## One curriculum, multiple representations
Any curriculum change initiated in PowerPoint OR any language of GitHub Pages must be propagated to all affected representations before publication. No format or language is exempt.
- 4A_AI_Bootcamp_Complete_Teaching_Deck.pptx (including speaker notes)
- bootcamp-zh.html (Traditional Chinese)
- bootcamp.html (English)
- Any future language or format; index.html and README.md when affected.

## Required workflow
1. Pull latest main; work on a branch. Inspect all representations before editing.
2. Identify the intended change and affected sections. Preserve unrelated content and formatting.
3. Apply equivalent changes to all representations, including learning objectives, sequence, examples, prompts, exercises, safety boundaries and acceptance criteria. Translate meaning, not merely words.
4. Use a common release version for all representations and record changes in CHANGELOG.md. For format-only changes, document why other files need no change.
5. Validate PPTX opens and renders, HTML renders and links work, and bilingual content is semantically equivalent. Include evidence and any limitations in the pull request.
6. Do not merge or publish an incomplete curriculum update. If a tool cannot edit a representation, stop and report the blocker; do not claim synchronization.
7. Resolve conflicting edits with human review; never silently overwrite another contributor's work.

## Enforcement
Use a pull request for curriculum changes. A file-level CI check is a minimum guard, not proof of semantic equivalence. Require human review of content and configure main branch protection to require the synchronization check. Long-term, migrate to a shared structured curriculum source and generate all outputs from it. Direct edits to any output must first be reconciled into that source.

中文：任何人修改 PPT 或任一語言網頁，均須在同一 PR 同步更新所有受影響版本，統一版本號並記錄變更。未完成同步及驗證，不得發布。若工具能力不足，必須明確回報，不得假稱完成。

## AI onboarding
Read AI-HANDOVER.md and all linked documents before editing. Review actual PPT and both HTML files. Act as a critical instructional design collaborator, discuss substantive changes before implementation, preserve approved decisions, and distinguish proposals from approved work. Use stable curriculum IDs. Report actual access and version gaps. The owner-authorized interim v1.5 HTML updates are not a synchronized release; PPT upload remains pending. Future curriculum changes follow the PR workflow above.
