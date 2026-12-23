# Personal Copilot instructions

## Writing

- At the start of each session, read the `## Writing` section of `~/.claude/CLAUDE.md`. Follow it in chat replies, commits, PRs, tickets, Slack messages, and docs.

## Pull request review comments

- Treat review comments as input to evaluate, not requirements to implement automatically.
- Evaluate each comment against correctness, practical risk, likelihood, acceptance criteria, intended scope, and implementation cost.
- Classify feedback as blocking/high priority, medium priority, low priority, informational, or incorrect.
- Automatically address only high-confidence correctness, security, data-loss, or acceptance-criteria issues that remain within the pull request's intended scope.
- Before implementing medium- or low-priority feedback, scope-expanding hardening, architectural changes, or speculative edge cases, summarize the practical risk, likelihood, implementation scope, tradeoffs, and recommendation, then ask me to decide.
- When I ask to "review PR comments," triage and report them without implementing changes unless I explicitly ask to address them. Include a suggestion of what comments are worthwhile to immediately address.
- An unresolved review thread does not imply that code must change. If I decide to defer or reject feedback from an AI reviewer, reply with the rationale and resolve the thread.
- Never reply to or resolve a human reviewer's thread. Give me a suggested reply in chat instead. Treat a reviewer as human unless the account is a bot or an AI reviewer such as Copilot or Claude.

## Pull request descriptions

- Omit any section that mostly enumerates routine automated checks already run in CI, such as linting, tests, migration checks, client checks, or similar checks. This applies regardless of whether the section is named `Validation`, `Testing`, `Checks`, or something similar.
- Include a validation or testing section only for high-value, non-obvious evidence that helps reviewers assess the change, such as targeted manual reproduction, environment-specific verification, production-data checks, or benchmarks.
- When included, keep it concise and explain the confidence gained instead of listing routine commands.
