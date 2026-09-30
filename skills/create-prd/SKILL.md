---
name: create-prd
description: Turns the current conversation into a structured PRD (Product Requirements Document). Use when the user asks to create, draft, write, or summarize a PRD, product spec, or requirements document from a discussion, brainstorm, or feature idea. Do not use for technical design docs, roadmaps, or user stories alone.
---

# create-prd

Convert the conversation so far into a well-defined PRD (Product Requirements Document).

## Principles

- **Source of truth is the conversation.** Only include what the user said, agreed to, or clearly implied. Never invent requirements, metrics, dates, users, or constraints.
- **Mark gaps, don't fill them.** If a section lacks information, write `TBD` and add a specific item to "Open Questions". Do not guess.
- **Separate facts from suggestions.** Anything not stated by the user but proposed by you goes under "Suggestions (unconfirmed)" and is clearly labeled.
- **Do not decide on the user's behalf.** Where the conversation shows multiple options with no decision, list the options and mark the decision as open.
- **Be specific and testable.** Rewrite vague statements ("fast", "easy") into measurable criteria only if the user provided the numbers; otherwise flag them as needing quantification.
- **Describe the what and why, not the how.** Keep implementation details out unless the user stated them as constraints.

## Workflow

1. **Scan the full conversation.** Extract: problem, target users, goals, features, constraints, decisions made, decisions deferred, rejected ideas, and stated risks.
2. **Check for critical gaps.** Critical = problem statement, target user, or core scope is missing or contradictory. If so, ask up to 3 concise questions before drafting. Otherwise, draft immediately and list gaps as open questions.
3. **Resolve contradictions.** If the conversation contains conflicting statements, use the most recent one and note the conflict under "Open Questions".
4. **Draft the PRD** using the template below. Omit no section; use `TBD` where empty.
5. **Output in chat as Markdown** unless the user asks for a file. After the PRD, add one short line offering a file export.
6. **Finish with a gap summary:** number of open questions and the 1–3 most blocking ones.

## Template

# PRD: [Product/Feature Name]

| Field | Value |
|---|---|
| Status | Draft |
| Author | [User name if known, else TBD] |
| Date | [Current date] |
| Version | 0.1 |

## 1. Summary
Two to three sentences: what is being built, for whom, and why.

## 2. Problem Statement
- Current situation and pain point
- Who is affected and how often (only if stated)
- Cost of not solving it (only if stated)

## 3. Goals
Numbered, outcome-oriented. Each goal maps to a success metric in section 5.

## 4. Non-Goals
Explicitly out of scope, including ideas discussed and rejected. State the reason if given.

## 5. Success Metrics
| Metric | Baseline | Target | Measurement method |
|---|---|---|---|
Use `TBD` for any value not provided.

## 6. Target Users and Use Cases
- **Persona/segment:** description, needs
- **Primary use cases:** short scenario per case

## 7. Requirements
### 7.1 Functional Requirements
| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-1 | The system shall... | Must / Should / Could | |

Priority uses MoSCoW (Must, Should, Could, Won't). Use only priorities the user stated; otherwise mark `TBD`.

### 7.2 Non-Functional Requirements
Performance, security, privacy, accessibility, compliance, reliability, localization. Include only what was discussed.

## 8. User Flow / Experience
Key steps of the main flow. Reference wireframes or designs if mentioned.

## 9. Acceptance Criteria
Testable statements per major requirement, preferably in Given/When/Then form.

## 10. Assumptions and Dependencies
- Assumptions (things treated as true but unverified)
- Dependencies (teams, systems, vendors, data, approvals)

## 11. Constraints
Budget, timeline, technology, legal, or organizational limits that were stated.

## 12. Risks and Mitigations
| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|

## 13. Milestones and Timeline
Only dates or phases the user provided. Otherwise `TBD`.

## 14. Open Questions
| # | Question | Why it matters | Owner | Blocking? |
|---|---|---|---|---|

## 15. Suggestions (Unconfirmed)
Best-practice recommendations you propose that were not part of the conversation (for example, a missing success metric or an unaddressed edge case). Each item must state the reason. The user decides whether to adopt them.

## Style Rules

- Use plain, direct language. No marketing tone.
- Spell out uncommon acronyms on first use.
- Use "shall" for requirements, "should" for recommendations.
- One requirement per row; avoid compound requirements joined by "and".
- Keep tables compact; use prose only for sections 1, 2, and 8.
- Do not exceed what the conversation supports. A short, accurate PRD beats a long, speculative one.

## Final Checklist (verify silently before output)

- [ ] Every requirement traces back to something in the conversation
- [ ] No invented numbers, dates, or names
- [ ] Every goal has a corresponding metric or a `TBD` flag
- [ ] Rejected ideas appear under Non-Goals
- [ ] Undecided choices appear under Open Questions
- [ ] Unconfirmed ideas appear only under Suggestions