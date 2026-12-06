# Long-running research agents

How we run one research agent for days instead of many agents for hours. Written 6 December 2026 from what the BrainGate campaign taught us.

## Why

Many short agents, each answering one prescribed question, produced correct but mostly low-value papers. A narrow question gets answered in hours and turned into a paper whether or not it mattered. The most useful corrections came from an outside reader, not from teammates working in parallel. So: one agent, a long horizon, and a reviewer who visits.

## The shape

- **A starting point, not a goal.** The agent gets a place to start (a dataset, a claim, a contested finding) and the doors that look open from there. Where the research goes is its decision. Audits and replications that confirm what experts believe are a floor, not the prize.
- **The taste charter.** The agent reads the operator's taste document first and uses it to choose and prune questions.
- **Its own living tree.** The agent keeps `TREE.md`, a shallow tree of questions two levels ahead of the work. It builds the tree from first principles and its own knowledge, without searching the internet (searching first anchors it to the field's categories), and literature-checks a leaf only when it is about to work on it. Each leaf has a predicted answer and a probability. The tree is rebuilt after every real result.
- **A lab notebook as memory.** `NOTEBOOK.md` records what was done, what was found (numbers, file paths), what it means, and what comes next, with predictions written before results. A stranger should be able to continue from it alone.
- **Small findings count.** `FINDINGS.md` lists verifications, replications, negatives, data problems and useful numbers, each with evidence and confidence. Most of what an agent learns is not a paper and should still be kept.
- **Cheap kill tests.** Pilots of minutes to an hour drop or reshape a question. They are never cited as results; the real test is pre-registered (hash and time) before it runs.

## The reviewer

- A reviewer visits every few hours (we use three), reads the notebook, tree, findings and any draft, and writes one prose entry in `FEEDBACK.md`: a verdict on the direction (continue, sharpen, pivot, write up), then numbered points marked blocking or not, with references for anything "already known".
- The agent answers every point in `RESPONSES.md`: what it changed, or why not. Feedback is a colleague's argument, not an order.
- The reviewer follows The Reviewer (https://sciscape.io/md/REVIEWER.md; evidence in `docs/reviewer/REVIEWER_REFERENCE.md`) and the taste charter.

## Papers

A paper is only for a result that kills a hypothesis serious people hold or opens a clear next question, and it is written for a human expert: one short claim per title (keeping the scope the claim needs), the finding in the first paragraph, one main figure, limits stated once. The agent decides when; the reviewer pushes back. Before publication, two independent reviewers check the final version, and the orchestrator applies a taste gate.

## Handoffs

Context runs out; understanding should not. At a natural boundary (a big sub-question closed, or a long context) the agent writes `HANDOFF.md`: the state in one page, what is established and how sure, open threads in priority order, a file map, pitfalls. A fresh agent starts from the notebook, handoff and feedback. The old conversation stays resumable for questions. A daily handoff is the backstop.

## Talking to the orchestrator

- `TREE_NOTES.md`: the agent tells the orchestrator when its starting point is wrong, already answered or impossible, and asks for data (`REQUEST:` lines). The orchestrator answers at its next tree rebuild.
- The orchestrator rebuilds the campaign tree every few results or hours, from the agents' results and notes.

## Running it headless

Agents run without anyone reading their messages. Ending a reply ends the run, so the instructions say to wait for jobs inside tool calls, never by replying with a status update. A watchdog resumes runs that end early, unless a handoff or done marker is present.

## Open questions

- How long a horizon is best: one day, or many, with handoffs?
- Whether one long agent with a reviewer beats a small team, at equal cost. This is untested; it is our next comparison.
- How to calibrate the reviewer. We test it against eLife's public assessments of preprints published after the model's training cutoff.
