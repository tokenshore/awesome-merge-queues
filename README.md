# Awesome Merge Queues

A curated list of open source merge queues, merge bots, CI gating systems and guides for keeping the main branch green.

When many people (or many coding agents) merge into the same branch, each change can pass its own tests and still break the build once it lands next to another change that was tested at the same time. A merge queue fixes this by testing changes in the order they will land: each change is rebased onto the main branch plus everything ahead of it in the queue, tested in that combined state, and merged only if those tests pass. The idea is old (it is sometimes called the "not rocket science rule": never merge anything that has not been tested as it will look after the merge), but it has become more pressing as teams run several AI coding agents in parallel on one repository. This list collects the open source bots, services, GitHub Actions and local queues that do this work, the forge features that provide it, and research on doing it at scale.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Merge queue bots and services](#merge-queue-bots-and-services)
- [CI systems with gating](#ci-systems-with-gating)
- [Local merge queues for parallel coding agents](#local-merge-queues-for-parallel-coding-agents)
- [GitHub Actions and helpers](#github-actions-and-helpers)
- [Forge features](#forge-features)
- [Related lists](#related-lists)

## Merge queue bots and services

- [bors](https://github.com/rust-lang/bors) - Rust rewrite of the bors merge bot, used to test and merge pull requests to the Rust compiler and other Rust project repositories.
- [bors-ng](https://github.com/bors-ng/bors-ng) - Merge bot for GitHub pull requests that tests batches of approved changes before merging them (archived; listed for its historical importance).
- [Bulldozer](https://github.com/palantir/bulldozer) - GitHub App from Palantir that merges pull requests automatically once they meet configured rules and checks.
- [gitea-mq](https://github.com/Mic92/gitea-mq) - Merge queue for Gitea, Forgejo and GitHub that serialises pull request merges so the main branch stays green.
- [Homu](https://github.com/servo/homu) - Merge bot that tests approved pull requests on top of the target branch before merging them, the predecessor of bors (archived; listed for its historical importance).
- [Kodiak](https://github.com/chdsbd/kodiak) - GitHub App that keeps pull requests up to date with their base branch and merges them automatically when they are ready.
- [Marge-bot](https://github.com/smarkets/marge-bot) - Merge bot for GitLab that rebases each approved merge request, waits for its pipeline and merges it.
- [MergeLoop](https://github.com/agent-labs-dev/mergeloop) - Label-driven merge queue for GitHub that rebases pull requests, waits for required checks and can resolve rebase conflicts with an agent.
- [MergeRamp](https://www.mergeramp.com/docs/concepts) - GitHub App that queues pull requests with auto-merge turned on, updates each one with the latest base branch and waits for its required checks before GitHub merges it.
- [SubmitQueue](https://github.com/uber/submitqueue) - Uber's speculative merge queue that rebases and validates several changes in parallel to keep a large monorepo's trunk green.

## CI systems with gating

- [LUCI](https://github.com/luci/luci-go) - Chromium's continuous integration services, including the Change Verifier that runs pre-submit tests before changes land.
- [Prow Tide](https://docs.prow.k8s.io/docs/components/core/tide/) - Prow component used by Kubernetes that retests and merges batches of pull requests that meet merge requirements.
- [Zuul](https://zuul-ci.org/) - Project gating system from OpenDev that tests changes in the order they will merge, including across several repositories.

## Local merge queues for parallel coding agents

- [brat](https://github.com/tokenshore/brat) - Multi-agent harness for coding agents whose Refinery component runs a merge queue for the agents' work, with state kept in git (maintained by the list authors).
- [Claude Code Merge Queue](https://github.com/funador/claude-code-merge-queue) - Local merge queue for several Claude Code agents working in parallel on one repository.
- [DeployBot](https://github.com/Forward-Future/DeployBot) - GitHub merge queue for coding agents in which agents prepare and review pull requests and a human gives the final merge decision.
- [git-mq](https://github.com/stefanpenner/git-mq) - Local pull requests, stacked worktrees and a merge queue kept in Git refs, designed for coding agents.
- [git-runway](https://github.com/rokartur/git-runway) - Local merge queue for parallel coding agents that verifies branches in batches on warm worktrees and lands only passing work, a Rust reimplementation of git-mq's ideas.
- [jjq](https://github.com/paulsmith/jjq) - Lightweight local merge queue for Jujutsu that queues revisions and lands them on trunk after checks pass.
- [mergetrain](https://github.com/yongjip/mergetrain) - Local merge queue for parallel LLM agents in Git worktrees that tests combined changes before they land.
- [o8](https://github.com/o8-run/o8) - Review and merge layer for coding agents that sends changes back until they pass review and then merges them.
- [Piper](https://github.com/joelhooks/piper) - Merge-train landing service for swarms of agents that lands pull requests one at a time and investigates failed checks.
- [Plyline](https://github.com/plyline-flow/Plyline) - Git-only workflow for parallel AI coding agents in which branches merge one at a time as their checks pass.

## GitHub Actions and helpers

- [automerge-action](https://github.com/pascalgn/automerge-action) - GitHub Action that merges pull requests automatically once they are ready, optionally updating them from the base branch first.
- [merge-queue-action](https://github.com/autifyhq/merge-queue-action) - GitHub Action that merges labelled pull requests one at a time in a queue.

## Forge features

- [GitHub merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) - GitHub documentation for its built-in merge queue, including grouping and required checks.
- [GitLab merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/) - GitLab documentation for merge trains, which test each merge request together with the ones queued ahead of it.
- [SubmitQueue documentation](https://uber.github.io/submitqueue/) - Design documents and guides for SubmitQueue's speculative approach to merging at scale.

## Related lists

- [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators) - Tools for running and coordinating several AI coding agents.
- [awesome-ci](https://github.com/ligurio/awesome-ci) - Continuous integration services and tools.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by tokenshore, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
