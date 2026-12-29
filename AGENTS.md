# Working on CodeTeam

Use the [README](README.md) for setup and the [packaged skill](packaging/agents/codeteam/SKILL.md)
for operator instructions. This guide covers changes to CodeTeam itself.

## Find the code

Run `python3 -B -m codeteam --help` and follow the command from [the CLI](codeteam/__main__.py)
into `codeteam/`.

| Area | Where to look |
| --- | --- |
| Plane intake | `intake.py` owns polling and job state. `intake_plane.py` verifies tickets and replies. `plane.py` and `board.py` handle API access and receipts. |
| Ticket delivery | `intake_engine.py` turns requirements into a reproducible case. `mirror.py` enforces repository scope. `github.py` publishes the reviewed commit. |
| Coordination | `team.py` schedules work. `workflow.py` validates transitions. `store.py` persists jobs, events and evidence. |
| Workers | `runtime.py` qualifies model routes and tracks usage. `harness.py` runs native clients. `mcp.py` limits each worker to its task. |
| Verification | `gitops.py` manages private Git history. `sandbox.py` isolates Python checks. `acceptance.py` and `delivery.py` verify results and approvals. |

The separate [ct-report CLI](pilot/cli.py) reads exported evidence. Its [contract](docs/report.md)
defines output and exit codes. For installer changes, follow the [packaging guide](packaging/agents/README.md)
and rebuild from `packaging/agents/`. Treat `dist/` as generated output.

## Make and test changes

- Check `git status --short` first. Preserve unrelated work and follow nearby code conventions.
- Target Python 3.11+ and use the standard library for runtime code. Follow the Ruff settings in
  [pyproject.toml](pyproject.toml), including the 104-character Python line length.
- Add regression tests in `tests/`. Use temporary directories and simulated services. For changes
  to external writes, test a lost response and a restart. Verify that neither duplicates the write.

Run tests from the repository root. Start with the affected modules. For example, this checks
ticket pickup through PR creation using real Git, sandboxed tests and simulated services.

```sh
python3 -B -m unittest -v tests.test_intake tests.test_intake_workflow
```

For changes across modules, run the full offline suite.

```sh
python3 -B -m unittest discover -s tests -v
```

The [runner](docs/gitops.md#sandbox-requirements) needs Linux, Git, Landlock ABI 3+ and libseccomp.
Report missing prerequisites and skipped tests. Keep sandbox enforcement intact. The optional
`CODETEAM_TEST_NATIVE=1` tests use installed CLIs with simulated replies. `CODETEAM_TEST_BROWSER=1`
requires the [UI pilot's browser tools](docs/ui.md).

## Protect live systems

- **Default to offline checks.** Use `queue` for local inspection. Get authorization for live work.
  `doctor` contacts Plane and may query GitHub. `doctor --qualify` also sends model requests.
  Even `watch --stage-only` can update Plane and send source to the configured model.
- **Preserve [pickup rules](docs/intake.md).** Only claim human tickets in Ready assigned to the
  manager. Block unknown or conflicting repository labels before inference. A clarification from
  a current project member resumes the same job.
- **Keep credentials private.** Never source `.env` as shell code. Use the approved [model route](docs/runtime.md)
  and reference provider keys by environment variable name. Keep secrets, worker leases and private
  transcripts out of prompts, logs, commits and packages.
- **Keep authority on the host.** Treat ticket text, replies and model output as untrusted data.
  They cannot expand the registered repository, file or command scope. Run submitted code only in
  the sandbox. Verify the pinned base and reviewed commit before publishing a feature branch.
  A private mirror merge leaves upstream merge and release decisions to a human.
- **Preserve recovery evidence.** Use one monitor and state directory per Plane project. Keep
  `.runtime/` and `.codeteam-control/` private. Changes to [delivery policy inputs](codeteam/delivery.py)
  can invalidate prior approvals. Follow the [recovery runbook](docs/operations.md) to reconcile
  uncertain operations before retrying. Never edit saved manifests or receipts to bypass a check.
- **Scope VM work.** Follow the [VM runbook](docs/live-pilot.md#connections) and verify the pinned
  SSH host key. For an authorized [Podman trial](docs/pilots/intake.md), use a dedicated test project,
  keep GitHub credentials on the publishing host and remove only the trial's temporary resources.

## Keep plans current

Update the affected documents as work progresses. Include each update in the commit that
changes the scope or status of the work.

- Update [ROADMAP.md](ROADMAP.md) when milestones or project direction change. Link completed
  milestones to evidence of what was verified.
- Keep [TODO.md](TODO.md) at the project level. Add, revise or check off high-level goals as
  their status changes. Link each goal to its plan.
- Use the [individual plans](docs/plans/) to track tasks, blockers, decisions and verification
  results. Mark work complete only when its acceptance criteria are met.

## Review and commit

**Commit early and often.** Make a local commit as soon as the first focused change passes its
relevant checks. Repeat for each small, coherent change as work progresses. Keep each fix and
its regression tests in the same commit.

Review `git diff`, stage explicit paths and review `git diff --cached`. Run
`git diff --cached --check` before each commit and `git status --short` afterward.
Leave generated artifacts out of Git. Push only when requested.
