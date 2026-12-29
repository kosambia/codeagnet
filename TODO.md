# CodeTeam project to-do list

See the [roadmap](ROADMAP.md) for progress and scope. Each goal links to its tasks and verification steps.

- [x] [Demonstrate the BMAD lifecycle for new and existing projects with simulated services.](docs/plans/full-lifecycle/plan.md) [Evidence](docs/plans/full-lifecycle/08-release-readiness/status.md#bookshop-rehearsal)
- [x] [Reopen affected work after a requirement changes on a confirmed single-host plan.](docs/plans/full-lifecycle/04-discovery/status.md#revised-requirements)
- [ ] [Verify live BMAD handoffs, upgrades between official releases and distributed replanning.](docs/plans/full-lifecycle/plan.md)
- [ ] [Verify clean installation and deployment isolation.](docs/plans/init/implementation.md#phase-0-isolate-the-pilot)
- [ ] [Preserve independent review when tasks change.](docs/plans/init/implementation.md#state-and-ownership)
- [ ] [Qualify mixed-agent teams for live work.](docs/plans/existing-project/plan.md#finish-phase-6-in-parallel)
- [x] [Implement optional distributed workers with 1 to N Claude Code or Codex instances for N roles and verify isolated pickup on one VM.](docs/plans/distributed-workers/plan.md) [Evidence](docs/plans/distributed-workers/verification.md)
- [x] [Deliver one live Plane ticket through four Claude Code and Codex workers across two machines and verify a persistent Gitea pull request.](docs/plans/distributed-workers/live-trial.md) [Evidence](docs/plans/distributed-workers/verification.md#two-machine-trial)
- [ ] [Verify multi-machine delivery and outage recovery with live Plane or Jira Cloud projects and both Git draft modes on GitHub, Bitbucket Cloud, GitLab.com and private Gitea.](docs/plans/distributed-workers/plan.md#6-enable-bounded-parallel-work-and-verify-rollout)
- [ ] [Prove reliable recovery from interrupted jobs and host loss.](docs/plans/init/implementation.md#recovery-after-host-loss)
- [ ] [Demonstrate repeatable delivery across existing repositories.](docs/plans/existing-project/plan.md#7d-decide-whether-to-extend-access)
- [x] [Organize Plane tasks and subtasks, link dependencies and record activity.](docs/plans/plane-subtasks/plan.md)
- [x] [Verify requirement coverage and dependency order across independent plans.](docs/plans/plane-subtasks/reliability.md)
- [x] [Verify local implementation and Plane progress through a reviewed private merge.](docs/plans/plane-subtasks/bookshop.md)
- [ ] [Complete a fresh ticket autonomously through a verified local merge.](docs/plans/plane-subtasks/autonomy.md)
- [ ] [Verify Jira Cloud in a live project and coordinate shared rate limits.](docs/plans/jira-cloud/plan.md)
- [x] [Verify private distribution and offline releases.](docs/plans/github-readiness/plan.md)
- [ ] [Investigate using the current client model for interactive work.](docs/plans/github-readiness/plan.md#later-work)
