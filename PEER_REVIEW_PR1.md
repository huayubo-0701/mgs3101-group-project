# Peer Review of Yubo's PR #1

Quanyin1211 submitted a formal COMMENT review: [view review](https://github.com/huayubo-0701/mgs3101-group-project/pull/1#pullrequestreview-6200048782).
This records peer feedback and does not approve the merge. The main findings
are summarized below; the linked GitHub review is the authoritative record.

## Review text

I checked the initial analysis at dd1a139 and executed every Python code cell
in order, including the original split and the two required stability settings.
The notebook runs without Python errors and reproduces the main written
results. The adaptation excludes post-outreach predictors, models gift size
only among converters, and treats value coverage as retrospective rather than
incremental revenue.

The team information is now complete. Before final submission, please refresh
all saved outputs in one environment: the saved logistic AUC is 0.566 while the
text and the reproduced result are 0.567. The saved Part 5 segment counts also
show Direct Mail/Email as 41/29 while the text and reproduced list give 40/30.
Quanyin's follow-up Part 4 change fits encoding on training data only and adds
a later-campaign holdout. Boyuan should incorporate that weaker temporal result
into the final recommendation. Individual contribution evidence, peer approvals,
the final Run All and v1.0 remain team integration tasks.

An approving teammate review is still required before merging, as specified
in the course workflow.
