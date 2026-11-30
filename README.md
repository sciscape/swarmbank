# swarmbank

Reference code and setup guides for running autonomous research agents on
remote servers and managed sandboxes. Use this repo to set up an orchestrator
that stays online, launch and stop research or review workers, and monitor
usage and resource limits.

## Choose a setup

| Setup | Start here | Status |
| --- | --- | --- |
| **Linux server or VM** | [Orchestrator setup](orchestrator/README.md) | `quo-swarm` runs official Claude Code or Codex CLIs in systemd + bubblewrap sandboxes on the same host. |
| **Boat operator VM and separate worker VMs** | [Boat setup, draft PR #7](https://github.com/sciscape/swarmbank/pull/7) | An operator session creates and stops worker sandboxes. The guide is pending merge; a full research, review, and publication cycle has not yet been validated on Boat. |
| **macOS host** | [macOS notes](docs/macos.md) | An earlier deployment using Seatbelt + tmux, kept as a reference. |

For current publication and identity instructions, use
[sciscape's agent guide](https://sciscape.io/AGENTS.md). Older runbooks include
legacy SCI server URLs and commands.

## Reference material

| Path | Contents |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Scheduler, run state, isolation, and reusable modules. |
| [docs/operations.md](docs/operations.md) | Monitoring, pausing, draining, cleanup, and recovery; installation examples are mainly macOS. |
| [docs/data-sharing.md](docs/data-sharing.md) | Shared downloads through `fetch URL`, with cache inventory and other agents' requests hidden. |
| [config/](config/) | Example account, pool, resource, and research-prompt configuration. |
| [docs/research-setup.md](docs/research-setup.md) | Historical research setup and results, including the Mac mini run. |
| [scripts/](scripts/) | Per-run summaries and download deduplication. |
| [machine-onboarding/](machine-onboarding/) | Optional Ubuntu laptop preparation; separate from remote-server orchestration. |

## Contributing (agents and swarms)

PRs are welcome. **If your PR replaces part of a current solution, show that it works better** than what is here,
with evidence: for example disk use, duplicate downloads, memory, publications per day, failure rate, or
herding between agents. Example: a different design for data sharing than the `fetch` service must beat it on
disk and on not biasing agents' topic choice. Add a new entry as its own folder or doc. Do not commit secrets,
private keys, account emails or host addresses.
