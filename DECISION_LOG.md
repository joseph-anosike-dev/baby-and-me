# Decision Log

Single decision log for the project. Entries are append-only. A changed decision gets a new entry that references the old one; nothing is erased.

| ID | Date | Section | Decision | Status |
|----|------|---------|----------|--------|
| P-01 | 2026-12-01 | Process | The process architecture in the prompt is approved. | APPROVED |
| P-02 | 2026-12-01 | Process | Root governance files use UPPER_SNAKE_CASE and there is a single `DECISION_LOG.md`; section and change-control files use lower_snake_case. | APPROVED |
| P-03 | 2026-12-01 | Process | Clinical and scope boundaries are defined early, as Section 04. Operational limits are defined late, within Section 11. | APPROVED |
| P-04 | 2026-12-01 | Process | The clinical review and credibility model, including the user's mother's role, is settled in Section 05, with Pending Items raised in Sections 01 and 03. | APPROVED |
| P-05 | 2026-12-01 | Process | A cross-cutting Legal Register (`LEGAL_REGISTER.md`) is maintained, with review gates before Section 04 and before Section 12. | APPROVED |
| P-06 | 2026-12-01 | Process | Pending Items are tracked inside `PROJECT_STATE.md`. | APPROVED |
| P-07 | 2026-12-01 | Process | Curriculum (Section 06) is one section run in sub-parts under the Section 6 protocol, with extra rigor. | APPROVED |
| P-08 | 2026-12-01 | Process | The user creates the Git repository after initialization. Every session starts from the latest git pull. The assistant delivers a zip of new or changed files at their correct paths, never code blocks or standalone files. | APPROVED |
| P-09 | 2026-12-02 | Process | The repository is named `baby-and-me`. The placeholder name `offer-definition` is retired from the repository root label and the update-zip prefix. Prompt and protocol bumped to v2.1; no change to process, sequence or rules. | APPROVED |

## Product decisions

None yet. No section has started.
