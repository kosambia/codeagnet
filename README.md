# CodeTeam

CodeTeam is an AI software engineering team that turns tickets into tested pull requests or merge requests. It asks for clarification, breaks work into subtasks, implements changes in a private Git mirror, and links the reviewed change to the original ticket. A human decides whether to merge.

**Plane is the first supported task management integration.** CodeTeam 0.3.0 picks up **Ready** tickets assigned to the manager in a [private Plane project](docs/intake.md). The current source also includes an [experimental Jira Cloud adapter](docs/distributed-board.md#jira-cloud).

[Distributed workers](docs/distributed-workers.md) are optional. Assign N roles to
1 through N Claude Code or Codex instances, each with its own OS account. Workers
connect to one project monitor over private HTTPS. Plane or Jira shows the work.
Choose a private draft repository or restricted project branches on GitHub,
Bitbucket Cloud, GitLab.com or [private Gitea](docs/distributed-git.md#private-gitea).
See the [two-machine trial](docs/plans/distributed-workers/live-trial.md) and
[verification results](docs/plans/distributed-workers/verification.md).

The [BMAD lifecycle](docs/plans/full-lifecycle/plan.md) supports
[existing repositories and new private GitHub projects](docs/intake.md#request-a-capability-or-a-new-product).
Use Python CLI projects with offline `unittest` suites or
[JSON components](docs/stacks.md) written in Python, JavaScript or erasable TypeScript.
On a single-host GitHub monitor, follow up on a [submitted review or assess a commit
for release](docs/feedback-and-readiness.md). Those commands never merge or deploy.

Run `codeteam bmad verify` for an offline check with scripted responses.
The [operator guide](docs/operations.md#update-bmad-independently) covers independent
updates and rollback. New products and features use BMAD automatically. Existing repair
profiles can opt in with `"bmad": true`. The [two bookshop trials](docs/plans/full-lifecycle/08-release-readiness/status.md#bookshop-rehearsal)
used simulated board, model and GitHub services.

```mermaid
flowchart LR
  A[Ready ticket] --> B[Ticket monitor]
  B --> C[Private Git mirror]
  C --> D[Workers and independent review]
  D --> E[Sandboxed checks]
  E --> F[GitHub pull request]
  F --> G[Human merge decision]
```

## Choose how to run CodeTeam

| Start here | What you get |
| --- | --- |
| [Claude Code or Codex CLI](#install-the-skill) | Ask your existing client to run the bundled commands. |
| [Standalone CLI](#install-the-standalone-cli) | Run the same workflow from a terminal or a dedicated service account. |

Both paths run on Linux x86-64 or arm64 with Python 3.11+, Git, Landlock ABI 3+
and libseccomp. See the [sandbox requirements](docs/gitops.md#sandbox-requirements).
No container is required. From the source root, build both packages offline with
pip, setuptools 68+ and wheel already installed.

```sh
python3 -IB packaging/agents/build.py
```

### Install the skill

Choose `codex`, `claude` or `both`. Preview the destination before installing.

```sh
python3 -I dist/codeteam-0.3.0-agents.pyz both --dry-run
python3 -I dist/codeteam-0.3.0-agents.pyz both
```

Open a fresh client session and try one prompt.

- **Claude Code** — `/codeteam Run an offline repair drill and summarize the checks.`
- **Codex CLI** — `$codeteam Run an offline repair drill and summarize the checks.`

The [skill guide](packaging/agents/README.md) covers direct verification, upgrades and removal.

### Install the standalone CLI

Use a fresh virtual environment. The host pip (22.3+) installs the wheel directly
so the virtual environment needs no bundled pip.

```sh
python3 -m venv --without-pip .venv-codeteam
python3 -Im pip --python .venv-codeteam install --no-index --no-deps dist/codeteam-0.3.0-py3-none-any.whl
export PATH="$PWD/.venv-codeteam/bin:$PATH"
run="$(mktemp -d)/demo"
codeteam rehearse "$run" --repair-drill
codeteam export "$run" | ct-report - --json
```

Both drills use scripted replies. Expect a failed first patch, a repair, a private
merge and a pending simulated release. They need no Plane, GitHub or provider credentials.

### Process real tickets

The skill launches CodeTeam. Live workers use a [separately configured model](docs/runtime.md)
and do not inherit the chat session. [Deploy the monitor](docs/deployment.md) and [register a project](docs/intake.md) before
processing a ticket. A live pass can send source to the provider, update Plane and
open a pull request. [Follow task dependencies](docs/intake.md#follow-tasks-and-dependencies)
to see what is waiting for review.

## Follow a ticket in Plane

For the [bookshop trial](docs/plans/plane-subtasks/autonomy.md), the local Qwen manager split one request into four groups and 15 subtasks. In this snapshot of CTINTAKE-60, the core fix is done. The domain group is open, with three of its six subtasks done and reporting in progress.

![Plane shows the bookshop groups with the six domain subtasks expanded and their individual states](docs/images/plane-hierarchy.png)

<details>
<summary><strong>Why checkout had to wait</strong></summary>

Open **Relations** on CTINTAKE-72. The checkout service needed cart, order and stock handling. Cart and orders were done when this screenshot was taken. The stock check was still waiting to start. Four other tasks depended on the service.

![Plane lists four tasks blocked by checkout and three prerequisites under Blocked by](docs/images/plane-dependencies.png)

</details>

<details>
<summary><strong>How to trace a task from assignment to review</strong></summary>

In **Activity**, CTINTAKE-70 shows the reporting task between its prerequisite (models) and its consumer (HTTP routes). Plane recorded the transitions through In Progress, In Review and Done. Open **Comments** for individual attempts and review decisions.

![Plane activity for reporting shows both dependency links and three state changes ending in Done](docs/images/plane-activity.png)

</details>

## Offline pilot and model routes

The original **ct-report** pilot builds a read-only CLI that explains whether a revision can merge and which checks are missing. The coordinator reviews each task, combines submitted files, verifies an installed package and automatically merges the tested revision into a **private pilot repository**. A human controls release.

The default rehearsal uses scripted answers and a local recording board. It makes no provider calls. The same host can run model sessions through Claude Code, Codex or OpenCode and synchronize with a separately configured Plane project. See the [verification record](docs/verification.md) and [live pilot runbook](docs/live-pilot.md). The [autonomy review](docs/pilots/autonomy.md) traces each operator intervention to a change and a regression check.

## Readiness for other projects

Three of the original seven live pilots reached the human release gate in one unattended launch. All used one model and one worker slot. The [implementation review](docs/plans/init/review.md) compares phases 0–6 with the evidence. The [pilot lessons](docs/pilots/lessons.md) include a replay of every merged package against the same 97 checks.

[Phases 7A and 7B](docs/pilots/phase7.md) add stronger acceptance and release controls and a second profile for [disposable Python mirrors](docs/mirror.md). Try `python3 -B ops/mirror_trial.py .runtime/linecount-demo` for an offline, scripted repair in a repository with history. Owner branches remain outside the workflow.

[Phase 7C](docs/pilots/phase7c.md) runs real agents on RaagMusicGen issue 42 in a [disposable UI mirror](docs/ui.md). It adds offline Node and Chromium checks, a dedicated Plane project, budget limits and verified patch and rollback exports. The maintainer controls acceptance and release.

## Roadmap

Maintainers can [build and verify an offline release](docs/releasing.md) from a clean local commit.

The [project roadmap](ROADMAP.md) covers pilot results, distributed workers and remaining Jira Cloud verification. The [project to-do list](TODO.md) links each open goal to its detailed plan.

## Try the CLI

From this checkout with Python 3.11 or later, try a report with a missing security review and stale QA.

```sh
python3 -m pilot examples/blocked.json
```

```text
abc123 blocked
missing.security  security-reviewer  complete the required check
stale.qa  tester  repeat the check on this revision
```

This example intentionally exits 1. Use `python3 -m pilot examples/ready.json --json` for a passing example. The [report contract](docs/report.md) describes the input fields and exit codes.

## Run the team offline

The controller requires Linux, Git, Landlock ABI 3 or later and libseccomp. See the [runner requirements](docs/gitops.md#sandbox-requirements). It needs no third-party Python dependencies, account credentials, Blender checkout or remote Git repository.

```sh
python3 -m codeteam rehearse .runtime/demo --repair-drill
python3 -m codeteam status .runtime/demo
python3 -m codeteam board .runtime/demo
python3 -m codeteam export .runtime/demo | python3 -m pilot - --json
```

Use a new directory for each rehearsal. To continue an existing run, use `python3 -m codeteam run .runtime/demo`. Omit `--repair-drill` for the direct path. The drill changes the parser in the first proposed patch so it accepts obsolete approvals. The independent tests catch the error. The manager returns the parser to its author and retains unrelated approvals. On success the reported `main` and `candidate` match. The release stays pending.

For installed commands, follow the [standalone quickstart](#install-the-standalone-cli).

## Run with models

A live project requires a trusted CLI executable and an explicitly registered provider. The operator file contains a [runtime object](docs/runtime.md), an optional [Plane board object](docs/plane.md) and an optional `workers` limit from 1 to 8. Start with [the example config](examples/native.json), replace the placeholder model, endpoint and binary as needed and keep the resulting file under `.runtime/`. Supply provider credentials through the named environment variables. The coordinator never sources `.env`. The separate VM helper reads three connection settings for operators.

```sh
python3 -m codeteam init .runtime/live --config .runtime/operator.json
python3 -m codeteam preflight .runtime/live
python3 -m codeteam qualify .runtime/live local-general
python3 -m codeteam routes .runtime/live
python3 -m codeteam run .runtime/live
```

Qualification sends three synthetic prompts to the configured provider. Running the team sends assignment context, source and review evidence to the chosen providers. Calls can incur charges. Qualify every combination you intend to use. A failed or changed combination remains unavailable. With no Plane settings, the board remains local even with real models. Use separate projects and account credentials for CodeTeam.

The manager proposes a dependency graph within the pilot contract and selects a route for each assignment. The runtime selects eligible routes for other turns, including reviews, by capability, task requirements, preferences, cost and capacity. The host starts fresh CLI processes and accepts structured responses. A [scoped worker session](docs/mcp.md) validates submissions. Only the host can advance Git or update Plane. Model output never runs as a host shell command.

## Operate and verify

[Pilot 7](docs/verification.md#seventh-pilot) passed its original 97 checks and received human approval for simulated release `1.0.0`. Reproduce that inventory with `python3 ops/run_audit.py --recheck --suite report97 .runtime/pilot-7`. The current 121 checks expose four additional failures on that archive. [Pilot 10](docs/pilots/phase7.md#pilot-10-verification) repaired the nesting defect, passed 121/121 and automatically merged into its private repository. After human approval, the host published and verified [simulated release `1.0.1`](docs/verification.md#tenth-pilot).

- [Operator runbook](docs/operations.md) covers inspection, retries, holds, permanent stop, checkpoints, automatic merge and human release decisions.
- [Git workspaces and acceptance](docs/gitops.md) describes the private repository, package and sandbox.
- [Provider configuration and qualification](docs/runtime.md) explains native routes, pricing and interrupted calls.
- [Plane integration](docs/plane.md) covers account separation, operator commands and recovery.
- [Approved plan](docs/plans/init/plan.md), [implementation phases](docs/plans/init/implementation.md) and [Blender regressions](docs/plans/init/lessons.md) record the design.

Run `python3 -m unittest discover -s tests -v` for the offline suite. Set `CODETEAM_TEST_NATIVE=1` for the two additional loopback tests with installed CLIs and simulated provider replies. The loopback tests have no upstream model access. See [verification](docs/verification.md) for details.
