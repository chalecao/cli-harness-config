---
description: Execute the complete harness development flow — planning, implementation, and verification闭环
---

Execute the Harness Development Flow with three-phase workflow integration:

## Phase 0: Session Start Recovery

On session start, automatically perform context recovery:

1. Read `docs/claude-progress.json` and extract:
   - Current in_progress feature
   - Current phase status
   - Pending features count
   - Completed features count
   - Any blockers in notes
2. Read `docs/features.json` and extract:
   - In-progress feature details
   - Next pending feature with priority
   - Feature statistics (done / in_progress / pending)
3. Output a startup summary showing:
   - Current progress status
   - Feature statistics
   - Startup checklist confirmation
4. If completed_features >= 10, suggest running `/harness:evolve` for archival

## Phase 1: Planning (harness:writing-plans)

1. Review the recovered context and confirm the feature to be implemented
2. If creative/design exploration needed, invoke `harness:brainstorming` first (mandatory handoff)
3. After brainstorming (or if not needed), invoke `harness:writing-plans` to create a structured implementation plan:
   - Decompose the feature into atomic, testable tasks
   - Define acceptance criteria for each task
   - Identify dependencies and potential blockers
4. Output a summary of the plan for user confirmation
5. Handoff to implementation: invoke `harness:executing-plans` or `harness:subagent-driven-development`

## Phase 2: Implementation (harness:test-driven-development)

1. Once the plan is confirmed, invoke `harness:test-driven-development`:
   - Write failing tests first based on acceptance criteria
   - Implement the minimum code to pass tests
   - Refactor while maintaining test coverage
2. Before each session ends, execute quality gates:
   - Run type checks (TypeScript: `tsc --noEmit`, Python: `mypy`, Go: `go vet`)
   - Run test suite and confirm all pass
   - Report any failures to user before stopping
3. After each session, persist progress:
   - Check if `docs/claude-progress.json` has changes
   - Auto-commit to git with message: "chore: update agent progress [skip ci]"
4. Track progress in `docs/claude-progress.json`:
   - Update in_progress feature status
   - Log completed tasks with timestamps
   - Record any blockers encountered

## Phase 3: Verification (harness:verification-before-completion)

1. Before marking completion, invoke `harness:verification-before-completion`:
   - Run full test suite and confirm all pass
   - Verify acceptance criteria are met
   - Run lint/type checks and confirm clean
2. Clean up and hand off:
   - Invoke `harness:finishing-a-development-branch` for branch management
   - **Must call** `harness:archive` to persist completed work

## Session Lifecycle (Continuous Loop)

1. **Session Start** → Phase 0 recovery → determine next action
2. **During Session** → Phase 1 → Phase 2 (may loop within phase)
3. **Session End** → Quality gates → Auto-commit progress
4. **Next Session** → Resume from where left off or start Phase 1 for next feature

## Cross-Skill Handoffs (Mandatory Rules)

| From | To | Rule |
|------|-----|------|
| `harness:brainstorming` | `harness:writing-plans` | **Must hand off** — brainstorming is terminal state |
| `harness:writing-plans` | `harness:executing-plans` or `harness:subagent-driven-development` | Choose based on task complexity |
| `harness:verification-before-completion` | `harness:finishing-a-development-branch` | Auto-trigger on verification pass |
| `harness:finishing-a-development-branch` | `harness:archive` | **Must call** — final state for any branch |

## Commands for On-Demand Checks

During any phase, use these commands as needed:
- `/harness:audit` — Health check on Harness setup
- `/harness:scan-entropy` — Detect code entropy drift
- `/harness:review-pr` — PR review and quality gate
