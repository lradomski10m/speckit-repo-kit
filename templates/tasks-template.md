---

description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `specs/[YYYY-MM-DD-feature-name]/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: REQUIRED. Every functional requirement gets a test task or a named validation check
(a repository check, a registered benchmark, a CI job) in the story that delivers it.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [M:x] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[M:x]**: Model for the subagent that executes the task: `haiku` (lookups, mechanical edits),
  `sonnet` (most implementation and tests), `opus` (hard design, debugging, review). Medium
  reasoning effort unless the task says otherwise. Every task carries it, including tests, checks,
  browser checks and docs.
- **[supervisor]**: Takes the place of `[M:x]` on the steps the supervisor does itself: reviewing,
  finalize and commits.
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

**Execution**: the agent running implement is the supervisor. It does not do `[M:x]` tasks itself:
it dispatches each one to a subagent with that model, runs every `[P]` group of ready tasks in
parallel (one message, several subagents), reviews the diffs and results, and ticks the task off.
A subagent that runs checks reports the exact commands, results and failures; the supervisor reads
that report and does not rerun them. Fixes are delegated too.

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` or `android/src/`
- Paths shown below assume single project - adjust based on plan.md structure

<!--
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.

  The $speckit-tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/

  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment

  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 [M:sonnet] Create project structure per implementation plan
- [ ] T002 [M:sonnet] Initialize [language] project with [framework] dependencies
- [ ] T003 [P] [M:haiku] Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 [M:sonnet] Setup database schema and migrations framework
- [ ] T005 [P] [M:opus] Implement authentication/authorization framework
- [ ] T006 [P] [M:sonnet] Setup API routing and middleware structure
- [ ] T007 [M:sonnet] Create base models/entities that all stories depend on
- [ ] T008 [M:sonnet] Configure error handling and logging infrastructure
- [ ] T009 [M:haiku] Setup environment configuration management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (REQUIRED) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T010 [P] [M:sonnet] [US1] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T011 [P] [M:sonnet] [US1] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 1

- [ ] T012 [P] [M:sonnet] [US1] Create [Entity1] model in src/models/[entity1].py
- [ ] T013 [P] [M:sonnet] [US1] Create [Entity2] model in src/models/[entity2].py
- [ ] T014 [M:sonnet] [US1] Implement [Service] in src/services/[service].py (depends on T012, T013)
- [ ] T015 [M:sonnet] [US1] Implement [endpoint/feature] in src/[location]/[file].py
- [ ] T016 [M:sonnet] [US1] Add validation and error handling
- [ ] T017 [M:sonnet] [US1] Add logging for user story 1 operations

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2 (REQUIRED) ⚠️

- [ ] T018 [P] [M:sonnet] [US2] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T019 [P] [M:sonnet] [US2] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 2

- [ ] T020 [P] [M:sonnet] [US2] Create [Entity] model in src/models/[entity].py
- [ ] T021 [M:sonnet] [US2] Implement [Service] in src/services/[service].py
- [ ] T022 [M:sonnet] [US2] Implement [endpoint/feature] in src/[location]/[file].py
- [ ] T023 [M:sonnet] [US2] Integrate with User Story 1 components (if needed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3 (REQUIRED) ⚠️

- [ ] T024 [P] [M:sonnet] [US3] Contract test for [endpoint] in tests/contract/test_[name].py
- [ ] T025 [P] [M:sonnet] [US3] Integration test for [user journey] in tests/integration/test_[name].py

### Implementation for User Story 3

- [ ] T026 [P] [M:sonnet] [US3] Create [Entity] model in src/models/[entity].py
- [ ] T027 [M:sonnet] [US3] Implement [Service] in src/services/[service].py
- [ ] T028 [M:sonnet] [US3] Implement [endpoint/feature] in src/[location]/[file].py

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories, and the records every change keeps
current (design docs, agent guidance, ADRs). Keep the last six tasks in every task list.

- [ ] TXXX [M:sonnet] Code cleanup and refactoring
- [ ] TXXX [M:sonnet] Run quickstart.md validation
- [ ] TXXX [M:sonnet] Update `docs/design/` for every doc the plan's "Design context" names, create the ones
  it marks "will create" (from `docs/design/TEMPLATE.md`), and list this spec under "Built by"
- [ ] TXXX [M:haiku] Update agent context files if guidance changed (`AGENTS.md`, `CLAUDE.md`, the owning
  skill under `.agents/skills/`)
- [ ] TXXX [M:sonnet] Write ADR `docs/decisions/YYYY-MM-DD-<kebab-name>.md` for decision X (one task per item
  under the plan's "Significant decisions"; drop this task only when that list is "None")
- [ ] TXXX [M:sonnet] Run the repository's `verify`, then `test` commands (named in `AGENTS.md`);
  fix failures and report the exact commands, results and failures
- [ ] TXXX [M:sonnet] Start the app and check the change in it, in a browser if it has a web page;
  report what was checked and what was seen (drop this task only when there is nothing to run)
- [ ] TXXX [supervisor] Run `/speckit-finalize-run`: review, archive the spec into `specs/done/` in the feature
  PR, push, repair until branch CI and the PR's checks pass; people review and merge; afterwards
  `--from cleanup` offers worktree removal (explicit approval, branches kept)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task: "Contract test for [endpoint] in tests/contract/test_[name].py"
Task: "Integration test for [user journey] in tests/integration/test_[name].py"

# Launch all models for User Story 1 together:
Task: "Create [Entity1] model in src/models/[entity1].py"
Task: "Create [Entity2] model in src/models/[entity2].py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: a subagent tests User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
