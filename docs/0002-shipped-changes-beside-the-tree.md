# Shipped changes live beside the tree, not in it

**Status:** accepted (2026-07-29)

n8n ships roughly 11 releases, 44 feature changes and 100 fix changes per week, and we want
the site to answer "what shipped this week, which opportunity does it plausibly address, and
which earlier forum report does it match". We model the atom as a **Change** — one changelog
line keyed by its PR number (`chg:<pr>`) in a new `release_changes` table — and we point
**from the change to the opportunity**, never from the opportunity back to the change.
Shipped changes are therefore never OST nodes, never appear in a node's `evidence_ids`, and
contribute nothing to `node.score`.

## Considered options

- **(a) Release as the atom.** Rejected: `2.32.0` carries 44 features spanning `core`,
  `editor`, `ai-builder` and six node integrations. It does not catch *an* opportunity, it
  catches ten, so a release-level attachment answers nothing. Release-keying also
  double-counts backports — the S3 RFC-3986 fix ships in both `2.31.7` and `2.32.5`.
  PR-keying dedupes them into one Change with several release appearances. Extraction is
  effectively free: 1171 of 1173 real change lines carry a PR number, with one genuine
  collision in 1169.
- **(b) Shipped changes as Solution nodes with `status: "shipped"`.** Rejected as the
  storage model: a Torres solution is something *we* could build toward *our* outcome,
  whereas an n8n release is a third party's delivery. Sharing a band is a rendering
  decision (and we did adopt it — see Consequences); sharing the *tree* is not. Putting
  400+ shipped nodes in `ost_snapshots` would force the synthesizer to re-emit them every
  week, blow its 8192-token output cap, and risk ID churn on an append-only structure whose
  node-ID contract is the hinge of the time-slider animation. There is also a modelling
  smell: a release is already `rel:<tag>` evidence, so a shipped node would reference itself
  as its own evidence.
- **(c) Opportunity → change, via `evidence_ids`.** Rejected: recording a week's mapping
  would require the mapper to POST an OST snapshot, giving `ost_snapshots` a third author
  and doubling snapshot volume with rows that carry no tree change. The time-rail is meant
  to show the tree's history; mapping activity would drown it.
- **(d) Change → opportunity, in its own table.** Chosen. The tree keeps exactly two
  authors (the weekly synthesizer and human `tree-ops`), mapping volume never touches
  snapshot history, and a mapper failure cannot block a tree write.

## Consequences

- `chg:<pr>` is deliberately **not** an evidence ref. `evidence_ids` stays `rel:` / `sig:`
  only. A future reader tempted to "complete the set" should read this ADR first.
- **`node.score` is unchanged by shipping activity**, for the same reason Releases
  contribute zero: the score is defined as evidence strength and displayed under an explicit
  promise that it is not priority. Letting shipped changes move it would silently convert it
  into a residual-priority metric and retroactively change what every stored snapshot's
  scores mean. It is also empirically backwards — five credential fixes in a row usually
  indicate the credential problem is large, not shrinking. Opportunities instead carry
  separate, separately-named `shipped_count` and `matched_reports_count` readouts.
- The hero's band 04 renders candidates and shipped changes **together** as
  `04 · solutions`, even though only candidates are tree nodes. They are the same kind of
  thing at different states, and a node that flips from candidate to shipped must not
  teleport across the canvas mid-animation. The "not built" caption therefore lives on
  candidate nodes rather than on the band.
- The candidate → shipped flip is **derived at render time** from
  `release_changes.matched_solution_id`, not stored as a `NodeStatus`. This keeps
  `reconcile.ts` and the node schema untouched for a state that will fire perhaps twice a
  year.
- Because the mapper runs *after* the synthesizer (attachment correctness beats bucket
  freshness), outcome-relevant changes that attach to no opportunity — the **unattached**
  bucket — reach the synthesizer one week late. Accepted: on a weekly-cadence site the lag
  is invisible, whereas an attachment pointing at an opportunity the synthesizer has just
  reworded is a visible wrong answer.
- Two claims are enforced deterministically by the Worker rather than trusted from the
  model, because both are causal-sounding and both would be damaging if wrong: a signal may
  only be listed under a change when `signal.created_at < release.published_at`, and a
  `matched_solution_id` survives only when `solution.first_seen < release.published_at`.
  Hindsight presented as foresight is the single most damaging claim this site could make.
- Hard to reverse once weeks of verdicts accumulate against this shape — hence this ADR.
