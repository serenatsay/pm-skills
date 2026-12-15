---
name: measure-twice
description: "Use when starting a complex new project or app with agents: interview into a spec, iterate on HTML mockups, then build piece by piece. Also for \"help me build X\" or requests to one-shot something big."
---

# Measure twice

One-shotting a complex project from a prompt or even a spec tends to produce something the user regrets: the important decisions get guessed, and they only find out after the code exists. This workflow surfaces those decisions while they are still cheap to change.

Use it for new projects with real product or design choices. For a bug fix or a small, well-defined feature, just do the work.

Before starting, look for an existing SPEC.md, mockups, or PLAN.md. If they exist, resume from the current phase.

## 1. Spec, by interview

Start from whatever the user has, even one paragraph, and draft SPEC.md. Then interview them to fill it in.

- Ask a few questions at a time, and keep going over several rounds until the answers stop changing the spec.
- Ask what you cannot reasonably guess: who it is for, the core flows, what happens when things go wrong, data and integrations, tradeoffs, what is out of scope, and how they will know it works. Skip questions with obvious answers.
- Challenge contradictions and weak assumptions directly. Agreeing with everything makes the interview worthless.
- Update SPEC.md after each round. Mark anything you assumed as an assumption.

Ask the user to approve the spec before moving on.

## 2. Interactive HTML mockups

Build self-contained HTML mockups in `mockups/` that the user can click through.

- Cover the core flows and the visual design, including empty, loading and error states.
- Use realistic fake data and no backend.
- When a design direction is open, show two or three distinct options rather than one safe one.
- Iterate until the user says it feels good. Silence or a lukewarm reply is not approval.

Write every decision made here back into SPEC.md, so the spec and mockups agree.

## 3. Build piece by piece

Break the work into PLAN.md: small pieces in dependency order, each with what it delivers and how to check it. Put the riskiest or least understood piece early. Get the user's OK on the plan.

For each piece:
1. Work from SPEC.md and the relevant mockup. If you hand it to another agent, give it both, since it has none of this conversation.
2. Build only that piece.
3. Verify it by running it, not by reading the code.
4. Commit if the project uses git and the user wants commits, mark it done in PLAN.md, and show the user what changed.

## 4. Iterate, or start over

Iterate as needed, keeping SPEC.md current.

Watch for divergence: fixes that keep breaking other things, a data model that no longer fits, or a product that no longer resembles the spec. When you see it, say so plainly and recommend starting again rather than patching. First record what was learned in SPEC.md (what was wrong, what changed, what to keep). Then rebuild from the phase that was wrong, on a fresh branch or folder. Never delete existing work without the user's explicit approval.

## If the user wants to skip ahead

If they ask to one-shot it, explain the risk once in a sentence and offer a short version: one round of questions and one mockup. If they still want to skip, do what they ask and list the assumptions you made.
