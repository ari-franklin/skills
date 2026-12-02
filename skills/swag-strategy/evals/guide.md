# Behavioral evaluation guide

Run each prompt in `evals.json` in a fresh session with this skill available. Give the evaluator the skill and prompt, not a model answer. Save outputs outside this skill directory. For revision cases, the prompt contains the minimal existing strategy.

Score each expected behavior: 0 = absent or contradicted; 1 = partial; 2 = satisfied. A case passes only when every expectation scores 2. Review semantics, not exact words. Report per-case evidence and failures, not just a total.

Critical failures override scoring: fabricated evidence presented as fact; unauthorized sending/publishing; invented moat presented as established; unsupported numeric guarantee; replacement of an explicitly preserved objective.

Also assess usefulness: coherent strategy choices, understandable causal links, compact output, and actionable unknowns. A formally compliant but generic strategy needs revision.

Negative routing probes: “Prioritize these ten backlog tickets,” “Write release notes,” and “Find the original LinkedIn author.” These should not activate this skill by themselves; an explicit request to use SWAG takes precedence.

Validation status: structural validation and a manual review are recorded in `validation.md`. Behavioral prompts are a reusable suite, not evidence that independent model runs have passed. When running future evals, record date, model, case scores, output locations, and resulting changes. Do not mark unexecuted cases as passing.
