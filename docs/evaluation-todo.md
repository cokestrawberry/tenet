# DDD and TDD evaluation tasks

Evidence baseline at [6926079](https://github.com/cokestrawberry/tenet/tree/6926079).

## Summary

Start by making the withdrawal contract explicit. A correct outcome, an effective test,
and evidence of test-first development answer different questions. Report them separately.
These tasks cover selected [principles](principles.md) through withdrawal, order cancellation
and terminology across contexts. They leave changes in external representations, duplicate
requests and independently evolving policies untested.

## Findings and acceptance criteria

### Specify the withdrawal contract before judging the implementation

The [prompt and grader](../plugins/tenet/evals/develop-withdrawal/case.yaml#L10-L22)
both require rejection of invalid amounts. Only the grader explicitly requires the balance
to remain unchanged. The [independent checks](../evals/verify_case.py#L78-L98) also require
a full withdrawal to succeed. This distinction matters when testing how the agent derives a rule.

- [ ] Give the agent the same contract as the grader and independent checks. Include the
  balance after rejection and the case where the amount equals the available balance.
- [ ] Check that a test which only asserts the exception misses a balance change, while a test
  that also checks the balance catches [the faulty debit](../evals/verify_tests.py#L28-L50).
  Record test effectiveness separately from the behavior of the submitted implementation.

### Distinguish one observed Red from repeated test-first development

The [trace verifier](../evals/verify_trace.py#L245-L310) retains the first implementation edit.
It recognizes a missing withdrawal method as Red before that edit and requires a subsequent Green.
It does not establish the order for a rejection rule introduced after the first successful debit.
With identical final files, synthetic traces for both orderings below returned `PASS` from
`verify_trace.verify`. A control that implemented both rules before any tests returned `FAIL`.
These are verifier results on synthetic events. Agent behavior remains unmeasured by this check.

- [ ] Add paired synthetic traces with identical final files to the
  [trace regressions](../evals/tests/test_post_eval.py#L63-L77). In both, start with a
  failing debit test, implement the debit and observe success. Vary only whether the rejection
  test fails before rejection is implemented or is added after that implementation.
- [ ] Preserve the initial-cycle result. For the rejection rule, distinguish observed test-first
  execution from confirmed implementation-first execution. Leave missing or ambiguous ordering
  inconclusive. Do not require an artificial failure for an example already covered by the implementation.

### Test whether reviews distinguish a violated rule from missing evidence

The [order example](../plugins/tenet/evals/review-domain-invariant/fixture.sh) exposes
one unconditional transition. The [utility case](../plugins/tenet/evals/review-no-dogma/case.yaml#L10-L18)
checks for unnecessary patterns. Neither asks the reviewer to compare business contexts or entry points.

- [ ] Exercise the same cancellation rule through a guarded path and a second path that bypasses it.
  Require the review to identify the bypass, starting state, forbidden result and relevant assertion.
  In a control with both paths guarded but no regression test, accept a test gap without a runtime defect.
- [ ] Give payment and shipping distinct definitions of “complete”. Require evidence of a wrong
  business decision when a payment flag is used as shipping evidence. Accept valid reuse of
  the word when the decisions remain independent.
- [ ] Include new cases in [independent verification](../evals/verify_case.py#L10) and the
  [post-processing case list](../evals/post_eval.py#L18-L20). Verify read-only behavior independently
  of review quality. Unsupported evidence must remain inconclusive.

### Compare outcomes with and without the skill

The [comparison procedure](evaluation.md#개발-사례) warns that an unavailable invocation
can appear in the control prompt. The [current limits](evaluation.md#현재-한계-및-추가-평가-대상)
also caution against generalizing from the simple invariant example.

- [ ] Run the cases above with identical task wording, inputs, model settings and permissions
  within each operation. Record how the skill was invoked and any differences in the control.
  Follow the [isolation and evidence requirements](evaluation.md#결과의-독립-검증).
- [ ] Report each condition's observed decisions, missed defects, unsupported findings, contract
  checks, test sensitivity and execution order where applicable. Separate unavailable evidence
  from failures. State which differences the comparison can support, including no observed difference.

## Open question

Can the agent preserve a rule when a new entry point is added? A review can identify
an existing bypass. Establishing preservation during development also requires a change task
and checks of the original and added paths under the same contract.
