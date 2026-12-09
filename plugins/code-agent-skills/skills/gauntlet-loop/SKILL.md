---
name: gauntlet-loop
description: Create a .md file for a goal driven gauntlet loop
disable-model-invocation: true
arguments: $GOAL $OPTIONAL REFERENCES
argument-hint: 1. Provide the goal 2. Provide references
---

start by asking the user for these two arguments if he did not provide it yet: [GOAL] [OPTIONAL REFERENCES].

I want to run a Gauntlet Loop for this goal:

[GOAL]

Possible references or quality bars:

[OPTIONAL REFERENCES]

## What a Gauntlet Loop is

A Gauntlet Loop is a short, ambitious prompt that makes a coding agent keep building until its output beats a real reference. It works because the bar is concrete. Example: "build a browser shooter as good as the newest AAA shooters" becomes judgeable once a critic puts screenshots of the real game next to the agent's screenshots, without knowing which is which, and picks the better one. The agent keeps going until its version wins.

## The bar

Choose the strongest concrete bar that an agent can actually inspect and compare its work against. If I have not supplied one, propose a comp or measurement that plays the same role for this task that real screenshots of the reference game play in the example above: something real, existing, and directly comparable to the output (a reference image, a product screen, a benchmark number, a test suite, a published spec). Explain the bar in one sentence.

## The prompt

Then write a short prompt for Claude Code or Codex in this style:

- A few plain sentences in first person ("I want you to build..."), no headings, no lists.
- Sets an ambitious goal and names the bar directly ("at the level of X").
- Asks for the result to be excellent everywhere, and leaves the specifics to the agent.
- Tells the agent to fan out subagents, loop on each piece, and have a separate, harsh critic judge each piece against the bar side by side and blind.
- Tells it not to stop until the critic prefers our output.
- Names the tech stack only if the goal needs one.
- Ends with "Fan out subagents and ultracode."

Minimal is better here: we want the agent to decide the specifics.

Give the lead agent the goal and the bar, but let it choose the approach. Tell it to divide the goal into the smallest pieces that can be improved and judged independently. For each important piece, it should fan out a builder and a separate critic with fresh context.

Each critic must inspect the real output, compare it directly with the bar (using a blind A/B comparison when possible), identify the biggest remaining gap, and send it back for another round. Keep looping until our output wins or I stop the run.

Have the lead agent maintain a simple live progress page that shows the work evolving over time.

Have it use subagents and ultracode. Do not prescribe the architecture, exact decomposition, or a fixed number of rounds. Keep the final prompt short: about 100 to 150 words.

Write the final prompt to a .md file named after the goal (for example `gauntlet-<goal-slug>.md`) in the current directory, and show it to me.
