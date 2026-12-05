# GitHub Collaboration and Final Integration

Coordinator: Quanyin Li (Quanyin1211).

## Current handoff

- Base examined: yubo-analysis at dd1a13916b340172e6dc64090753819062b32b3a.
- Yubo's completed draft is in PR #1; main still contains the original template.
- Quanyin's Part 4 changes are on part4-logistic in [PR #2](https://github.com/huayubo-0701/mgs3101-group-project/pull/2), targeting main.
- Quanyin submitted a [formal COMMENT review](https://github.com/huayubo-0701/mgs3101-group-project/pull/1#pullrequestreview-6200048782) on Yubo's PR #1.
- The initial app write restriction was resolved by authenticated browser
  submission. Actual commits retain Quanyin1211 as their author.
- PR #2 includes five inherited Yubo commits until #1 is merged. Merge #1
  first, then review Quanyin's three follow-up commits. Preserve authorship.

## Integration sequence

1. Resolve feedback on Yubo's PR #1 and obtain an approving teammate review.
2. Merge PR #1 using Create a merge commit to retain the initial draft history.
3. Review Quanyin's PR #2 after #1; its three updates cover the model,
   classification figures and collaboration coordination.
4. Obtain another teammate's approval and merge PR #2 with its commits preserved.
5. Boyuan updates from main before submitting improvements to Parts 5–6.
6. Run final integration only after all reviewed sections are merged.

Suggested review cycle: Quanyin reviews Yubo; Boyuan reviews Quanyin; Yubo reviews
Boyuan. Each member should submit a formal GitHub review, not just acknowledge
the work in chat.

## Quanyin's three commits

| Commit | Scope |
|---|---|
| Part 4: fit preprocessing on training data and validate later campaigns | Training-only encoding, baseline metrics, precise capacity, temporal validation, written interpretation |
| Part 4: visualize classification errors and outreach trade-offs | Green confusion matrices, budget/lift chart, ROC and precision–recall curves |
| Coordinate team responsibilities and final submission evidence | Updated roles, contributions, run instructions, learning notes and integration checklist |

## Items for teammates

- Yubo: keep the majority baseline and the conditional-donation interpretation;
  leave historical commits attributed to their original author.
- Boyuan: refresh the Part 5 saved table at final integration. The original
  environment's main split reproduces 92 Event, 40 Direct Mail, 30 Email and
  3 Social Media prioritized leads; an older saved table shows 41/29 for the
  middle two groups. Text and final outputs must agree.
- Boyuan: consider the supplementary temporal result in the final recommendation:
  AUC 0.559; 182 selected leads find 10/48 donors; 20.83% recall; 5.49% precision.
  This offers little improvement over the 5.26% temporal test conversion rate.
- All: the repository currently reports Public, while the original assignment
  asks for Private. Confirm the final visibility with the repository owner.

## Final submission checklist

- [x] Quanyin: 3 meaningful commits in PR #2, including this coordination update.
- [x] Quanyin: opened PR #2 and submitted a formal review on PR #1.
- [ ] Verify that the remaining members have at least 3 meaningful commits.
- [ ] Each member opened at least 1 PR.
- [ ] Each member submitted at least 1 formal peer review.
- [ ] Teammates approved the PRs before merge.
- [ ] All intended changes are on main.
- [x] CONTRIBUTIONS.md includes Quanyin's actual commit, PR and review evidence.
- [ ] Complete contribution evidence for the remaining members.
- [ ] Restart and Run All on main with TEST_SIZE = 0.25 and SEED = 17.
- [ ] Refresh saved tables and figures and reconcile written results.
- [ ] Confirm the deadline and final repository visibility with the owner.
- [ ] Create and push v1.0 after final review.
- [ ] Submit the repository URL.

Do not create the final release tag or declare team submission complete while
peer changes, reviews, final output refresh or contribution evidence are pending.
