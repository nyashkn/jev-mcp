# Running judgments over a corpus

The tools in [`tools.md`](tools.md) cover one call. This page covers what changes when you ask the same typed questions of hundreds or thousands of items, with two judges, and publish counts from the answers. It is project-neutral; the numbers below come from one real run.

## Shape of a batch

- One request per item, many questions per request. Questions are keyed by an opaque id; keep a side map from that id to your own `(question, target)` so each answer lands on the right row.
- Build larger patterns from the base types (`noul`, `choice`, `score`): compare = two passages plus a choice; rerank = a noul or score per candidate, ordering done in SQL; classify = a choice over a catalog; extract = a regex proposes spans, a choice picks one or none.
- Store the probabilities, not only the top answer. Confidence is derived: `(max p - 1/n) / (1 - 1/n)` for a choice, `max(p, 1 - p)` for a noul. Google clamps noul probabilities to 0.01 to 0.99.
- Send the whole text of the item when detail matters, and say where it is cut: a request-level text limit silently drops the tail.

## Wording is the lever

1. Read 10 to 14 items by hand and keep the cells you are sure of.
2. Run the questions, compare per question against your reading and between judges.
3. Reword weak questions as `<id>_v2` and re-ask only those.

Every `choice` needs an abstain option (`not_reported`) and an instruction saying when to pick it. In one run a "when did it happen" question got the same answer from both judges on only 6 of 14 items. One added sentence ("do not assume the usual case; if the text does not say, answer not_reported") raised agreement to 10 of 14, and the primary judge matched a hand reading on 7 of 7.

## Two judges

- One judge answers everything. The second re-asks contradictions, low confidence and abstentions. Keep both judges' raw rows; derive a consensus in a view (primary answer, filled from the second only where the primary abstained) and record which judge supplied it.
- Judges differ in temperament. One commits and assumes the usual case when the text is silent; the other abstains. Expect the second to under-call where the text is implicit.
- Track agreement and the confident-wrong rate: the share of the primary's answers above 0.7 confidence that the second contradicts.

## Counts that leave your repo

Use an answer only when both judges agree. Otherwise record `judges_differ`. Keep it as its own bucket: `not_reported` means both judges found the text silent, `judges_differ` means the cell is unreliable. Publish both numbers. Per-category counts built from overlapping categories will overlap; say so next to the counts.

## Cost and resumability

- Dry run first; have it print the request count and the text it will send. Estimate cost from the stored per-request cost of earlier runs.
- Give each widening step its own request-id prefix. Skip ids already stored for that model, so a re-run resumes and a wider run pays only for new items.
- Record cost on the first row of each request.
- A cap checked inside workers while jobs are already queued is soft and can overshoot. Keep each extra small, and check that the ledger starts from your real spend to date, not only from what the current table holds.
- Failed or capped requests should not be written; a re-run picks them up.

## Do not

- Do not overwrite one judge's rows with the other's.
- Do not treat a high-confidence answer as proof; judgments are signals.
- Do not widen before the narrow run agrees with your hand reading.
- Do not write verdicts into a shared graph before the owner has reviewed them.
