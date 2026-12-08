# pm-skills

Agent skills for product management work, usable in Claude and Codex.

## discovery-opportunity-tree

[SKILL.md](skills/discovery-opportunity-tree/SKILL.md)

Best used to decide what is worth building before you commit. It turns interview transcripts, reviews and feedback into an opportunity solution tree in FigJam.

- Opportunities trace to real quotes, with weak or disputed evidence labeled
- No solutions until enough people describe the problem; otherwise you get a research plan
- Each idea shows its proof today, the proof needed to build and why, and when to stop
- Start a new board, or paste an existing board link to add new transcripts

The tree follows Teresa Torres' opportunity solution tree. Confidence scoring loosely follows Itamar Gilad's Confidence Meter.

### Example (mock)

![Example opportunity solution tree with evidence key, confidence rubric and change log](docs/opportunity-tree-example.jpg)

### How to use it

**Install.**

- Claude Code: copy the `skills/discovery-opportunity-tree` folder into `~/.claude/skills/`.
- Claude app: add it as a skill if your plan and organization allow that.
- Codex: copy the same folder into `~/.agents/skills/`. To build FigJam boards, install the Figma plugin in the Codex app, or in the CLI run `codex mcp add figma --url https://mcp.figma.com/mcp`. Start it by typing `$discovery-opportunity-tree`, and restart Codex if it does not appear.

**Start a new tree.** Attach or paste your material and say:

> Use discovery-opportunity-tree on these. Start a new board. The product is [name] and the goal is [what you want to improve].

**What to expect.** This is how the skill is designed to work.

1. For private material, it asks whether participants agreed to this use and shows the redactions for your approval.
2. It shows the customer problems it found and recommends one. You choose.
3. If at least 3 people described that problem, it proposes ideas and tests. If not, it gives you a research plan.
4. It builds a FigJam board and gives you the link.

**Add more later:**

> Add these transcripts to this board: [your FigJam link]

It shows what would change and waits for your approval.

**Before you start**

- The AI model reads the raw files before redacting them. Remove anything it must not see on your own computer first.
- Check quotes and redactions yourself before sharing.
