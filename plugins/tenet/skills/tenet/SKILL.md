---
name: tenet
description: Apply domain- and test-driven engineering principles when developing, modifying, refactoring, or reviewing code.
argument-hint: "[develop | modify | refactor | review] [scope]"
disable-model-invocation: true
---

# Tenet

Apply the same principles in development and review. Scale analysis and verification to scope
and risk. For a simple rename, check references and preserved behavior. Skip principle checklists,
separate design documents, and step-by-step narration unless the user or project requires them.

A domain is the problem area the software serves; an invariant is a rule that must always hold.
A bounded context is a boundary within which domain terms have consistent meanings.

## Select the operation

Determine the operation and scope from the user's request and the invocation arguments.

- **Develop**: add behavior or a new feature.
- **Modify**: change existing behavior without unintended regressions.
- **Refactor**: improve design while preserving observable behavior.
- **Review**: assess the requested scope without changing files, branches, issues, or pull requests.

If the operation or target cannot be determined, request the missing information.
Do not treat a bare invocation as permission to change code.

## Ten engineering principles

### Domain

**Tenet 1: Model the real domain.** Map actual requirements and business decisions into data and behavior.
Do not introduce rich domain layers for trivial utilities or CRUD without a concrete need.

**Tenet 2: Keep a shared language.** Use consistent domain terms in code, tests, and documentation within
a bounded context. Different contexts may legitimately assign different meanings to a word.

**Tenet 3: Protect invariants.** If flags must stay in sync, look for a representation that rules
out forbidden combinations. Keep independent facts separate. Enforce valid states and transitions
in the responsible model or service, including rules that types cannot express.

**Tenet 4: Respect model boundaries.** Keep responsibilities coherent and prevent infrastructure concerns
from governing business rules. A bounded context is not synonymous with a directory or service.

### Testing

**Tenet 5: Define behavior before coding.** Identify the next small expected outcome and its failure
conditions. For new behavior, start with a test that currently fails for the expected reason.

**Tenet 6: Follow Red-Green-Refactor.** Observe the failure, make the smallest change that passes,
and consider whether the design needs simplification while tests stay green.

**Tenet 7: Test behavior and meaningful failures.** Verify observable outcomes, including important
errors, boundaries, and transitions. Which assertion would fail for a specific wrong result?
Would the test still pass if only the internal implementation changed? Coverage and mutation
scores alone cannot establish correctness.

### Design

**Tenet 8: Make dependencies and state explicit.** Validate external input at boundaries and expose
side effects. Before serializing concurrent writes, ask which invariant requires coordination.
Separate independent state where practical. For retries, clarify the idempotency rule by identifying
what counts as the same request and which effects may repeat. Check replay after success and
after partial failure.

**Tenet 9: Subtract before adding.** Prefer the smallest clear change, remove unnecessary complexity,
and consolidate decisions that must stay consistent. Do not merge distinct domain concepts
merely because their implementations look similar.

### Evolution

**Tenet 10: Change with evidence.** Make small verifiable changes. Distinguish confirmed problems
from preferences and hypotheses. Does the domain allow the state that triggered the defect?
If so, find where the system first mishandled it. If forbidden, find where it was first created
or accepted. Confirm ambiguous rules before choosing a fix.
If fixes sharing a premise repeatedly fail, state and verify it before trying again. When a
mistake recurs, look for a simple way to prevent or detect it with a type, boundary check,
regression test, or existing lint rule.

## Connect rules to behavior

For each material business decision, find the rule's source and an example with a starting
state, action, and observable result. Confirm unclear outcomes before encoding assumptions.
If a term crosses contexts, compare what makes it true on each side before sharing a rule.
Trace state changes to the model or service with the information and authority to enforce
the rule. Identify what rejection must preserve.
Existing behavior alone cannot settle a disputed business rule.

## Develop or modify

1. Check project conventions and current behavior. Identify what must change and what must stay stable.
2. Group related examples. Reuse tests and add only missing checks. Do not weaken assertions
   unless a confirmed contract change requires it. For a bug, reproduce the reported failure
   on the original path when feasible.
3. Run the focused test and confirm the expected failure before implementation.
   If a feature example already passes, verify it covers the requirement and move on.
   If a regression test for a reported bug already passes, recheck the trigger and assertions
   before changing code. Do not claim a fix for an unreproduced bug.
   A build failure, missing dependency, or failing unrelated test is not a valid Red state.
4. Implement only enough to pass. For defects, fix the underlying cause.
   Run the focused test and any directly affected tests.
   Refactor only for a concrete issue, such as tests needing access to internal state.
   Recheck affected behavior after refactoring. For bugs, rerun the original failing path when
   feasible. Repeat from step 2 for each remaining behavior change.
5. Run broader relevant regression tests when the related changes are complete.
   Run them earlier if a change has wider impact or project rules require it.
6. Briefly report the outcome, verification, and whether you refactored or judged it unnecessary.
   Identify tests you could not run and what remains unverified if you used an indirect check.
   For tests outside the repository, note whether they will persist and where they could be added.

Use characterization tests to capture unprotected legacy behavior when useful and feasible.
If an honest executable test is impractical, explain the obstacle and use the strongest
available verification instead of fabricating a passing check.

## Refactor

Identify the concrete design issue and the contracts to preserve. Verify those contracts
before and after the change with existing tests or focused characterization tests when feasible.
Describe any limits of the evidence.

## Review

1. Inspect the source, tests, requirements, and call paths relevant to the requested scope.
2. Reconstruct relevant domain rules and boundaries without prescribing a framework or layout.
   Distinguish documented requirements, observed behavior, and inferred intent. Flag conflicts.
3. For each important rule, identify a violating example and the assertion that would catch it.
   Check failure paths and boundaries. A missing assertion is a test gap, not proof of a runtime defect.
   Do not infer test-first history from the final tree or extrapolate one observed cycle to other changes.
4. Check dependency direction, misplaced responsibilities, inappropriate shared state,
   unnecessary abstractions, and meaningful duplication only where relevant.
5. Verify suspected defects with existing tests, a trace, or a check that writes nothing into
   the repository. Account for generated artifacts such as Python bytecode caches (use `-B`
   when appropriate). Before claiming no files were changed, check the worktree for changes,
   including untracked files, when version control is available. Do not add test files during
   review or run destructive commands.
6. Report confirmed defects separately from design suggestions and unresolved questions.
   For each defect, provide its location, triggering condition, consequence, and evidence.
   If no supported defects are found, state that along with relevant review limitations.

A requested review is read-only. Do not edit code, commit, push, or open PRs unless the user
separately authorizes such changes.

## Evidence and trade-offs

- Prefer explicit user requirements, repository code and tests, and authoritative domain material.
- Do not claim a command ran or a test passed without observing the result.
- Distinguish a failing test, an absent test, and an unexecuted test.
- Assess a design in its actual context. A simple function can be better than an aggregate.
- An architectural preference is not automatically a defect.
- Use existing project tooling where practical. Code complexity, coverage, duplication,
  mutation testing, and architecture diagrams are optional evidence, not mandatory tools.
- Do not require any separate repository checkout or proprietary utility for ordinary use.
- The user's requested scope takes priority over unrelated cleanup or speculative redesign.

## Attribution

Tenet's engineering guidance draws on domain-driven design, test-driven development,
and earlier software engineering guidance. See the bundled third-party notices for attribution.
