# pm-skills

Claude skills for product management work.

## discovery-opportunity-tree

[SKILL.md](skills/discovery-opportunity-tree/SKILL.md)

Best used to decide what is worth building before you commit. It turns interview transcripts, reviews and feedback into an opportunity solution tree in FigJam.

- Opportunities trace to real quotes, with source and date
- Thin, stale, synthetic and contradicted evidence is flagged
- Durable needs are separated from one-off requests
- You choose the target opportunity before any solutions are drafted
- Ideas get a confidence score and a test that could disprove them
- Start a new board, or paste an existing board link to add new transcripts, with a summary of what changed for you to approve

The tree follows Teresa Torres' opportunity solution tree. Confidence scoring loosely follows Itamar Gilad's Confidence Meter.

### Example

![Example opportunity solution tree with evidence key, confidence rubric and change log](docs/opportunity-tree-example.jpg)

Built by hand in FigJam with a made-up product, people and quotes to show the intended format. It is not output from a run of the skill, and not real research.

### Status

Early draft. An earlier version of this workflow was run once on public reviews. The skill as written has not been tested end to end, and the transcript, redaction and board update steps have never been run. Check redactions yourself before sharing anything.

### Use it

Copy the `skills/discovery-opportunity-tree` folder into `~/.claude/skills/` for Claude Code. Building the board needs a Figma connector; without one, you get the tree as a document.
