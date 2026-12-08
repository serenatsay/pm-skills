---
name: discovery-opportunity-tree
description: Best used to decide what is worth building before you commit. This skill turns interview transcripts, reviews, and feedback into an opportunity solution tree in FigJam, with tagged evidence traced to real quotes and weak spots flagged.
---

# Discovery to opportunity solution tree

Builds a Teresa Torres style tree (outcome, opportunities, solutions, tests) where every opportunity can be traced to real words from real people, and weak evidence is visible instead of smoothed over. Confidence follows Itamar Gilad's evidence-guided approach.

## 1. Collect sources

Accept pasted or attached transcripts, notes, support tickets, public reviews, or a connected tool (for example Granola). Say what could not be accessed (plan limits, sign-in walls, number of items read out of the total).

Tag each source with a type: interview, public feedback, product data, or synthetic. Record its date and, for public items, its link. Set aside items about a different company or product and report how many.

## 2. Redact before saving anything

Applies to private material such as transcripts and tickets.

Before starting, tell the user that doing this here means Claude reads the raw text. Anything that must not leave their computer has to be redacted locally first. Ask whether participants agreed to this use.

1. Find structured identifiers: emails, phone numbers, addresses, account and ID numbers.
2. Find names, companies and other details that could identify someone in context (a rare job title, a specific deal).
3. Show the proposed replacements and wait for the user to approve or edit them. Automated passes miss things, so do not save or publish first.
4. Use consistent placeholders ([Customer A], [Company B]) so speakers stay distinct and independent sources can still be counted.

Change nothing else in a quote. Do not keep the placeholder-to-name mapping in any output.

## 3. Extract quotes

Give each quote an ID, the redacted speaker or reviewer, source type, date written like "Dec 2025", and a link or transcript location. Copy wording exactly. If only a summary exists, label it a summary, not a quote. Verify secondhand claims at the original source or leave them out.

## 4. Form opportunities

Propose one outcome and label it proposed until the user confirms it. Phrase each opportunity as a customer need or pain, not a feature. Do not merge different needs to make evidence look stronger.

For each opportunity list its quote IDs with dates, and flag:
- THIN: fewer than 2 independent people. Several quotes from one person count once.
- STALE: newest quote more than 12 months old (default; the user can change it). Check whether the product has changed since.
- SYNTHETIC: synthetic material counts as zero evidence.
- COUNTER-EVIDENCE: note sources that contradict it.

Praise that shows a need is already well served is not an open opportunity.

Separate durable needs from one-off requests. Label a need durable only when independent people describe the same underlying problem, ideally in different contexts or at different times. Label a request from a single person or tied to a single deal, setup or incident as one-off for now. Keep it visible, say what evidence would change the label, and do not count repeated asks from the same account as separate support. Treat the label as a judgment call, not a fact.

## 5. Stop for approval

Show the opportunities, recommend a target with the reason and the closest alternative, and say which ones not to pursue now and what that gives up. Then wait. The user chooses.

## 6. Solutions and tests

Give the target about three distinct ideas. Score each out of 10 on how strong the evidence is that it will work, loosely following Gilad's Confidence Meter:
- up to 0.1: opinion, including ideas Claude or the team came up with
- 0.1 to 0.5: assessment such as estimates and reviews
- 0.5 to 3: data, with anecdotes at the low end
- above 3: only with real test results

Evidence that a problem exists is not evidence that a given solution works. Say the scores are judgment calls. Write each idea as a testable hypothesis, with the result that would disprove it, and give it the cheapest next test that would change the score.

## 7. Build the board

If a Figma connector is available, load its required skills, then create a FigJam file containing the tree and an evidence key (ID, date, short quote, link, flags, rules, coverage limits). Color thin opportunities. Reuse the same file when revising. Screenshot the board and fix cut-off text or crossing connectors.

Without Figma, give the same tree and key as a document.

Only redacted text goes on the board. Confirm with the user before putting private-source quotes on any board others can open. Keep quotes from public sources short.

## 8. Check and report

Check every quote, date and reviewer count against the source. Report in a few lines: the link, how weak or strong the evidence is, what was not covered, and the decision needed. Frame work about another company as an outside-in hypothesis, not a diagnosis.

If the chosen idea uses AI, offer to take it into evaluation design: failure modes, scoring rubric, test cases and launch bar.
