---
name: environment-preflight
description: Check that the actual execution environment can support substantial work before relying on it. Use for environment-dependent investigations, implementation, builds, tests, service access and delegated work. Skip routine tasks with no environment dependencies.
license: MIT
---

# Environment preflight

Start with the intended outcome and how you will verify it. Read the project's instructions and identify which steps need which capabilities. Check only those prerequisites, before the first dependent step. Repeat inside a new worktree, sandbox, container, runner or remote host for capabilities that may differ.

Keep checks read-only, bounded and within existing permissions. For research, inspect available evidence and permitted read-only status only. Leave anything requiring builds, tests, writes or extra access unverified. Never print secrets, connection strings or private identifiers. Do not log in, change accounts, provision resources or send work to another service as a probe.

## Check the execution context

- Confirm the actual host or target, OS, architecture, working directory and relevant permissions. Distinguish the controller from the machine running the command. Check network and filesystem restrictions where they matter.
- For repository work, confirm the root, branch, revision, intended base and outstanding changes. Before a remote operation, verify the expected identity and read access through the same transport. For example, check the intended branch with a bounded `git ls-remote --exit-code <remote> refs/heads/<branch>`. Public read access alone cannot establish identity or write access.
- Resolve tools in the shell that will run them. Compare active versions with project pins. Check dependency resolution from each affected package, including build tools and private packages. An existing lockfile or modules directory alone proves little.

## Check the operations the task needs

- Use the owning connectivity procedure. Confirm required VPN access before contacting a private target. Check the intended environment with a safe authenticated read. Distinguish a network restriction from rejected credentials.
- For an authorized test database, confirm the target is isolated and use the application's connection settings. Require a successful read such as `SELECT 1` or the expected Redis `PONG`. A listening socket that resets the query fails the check. Never substitute a live service.
- For browser work, check the selected executable and automation driver. When testing is authorized, verify they can open a blank page in an isolated session before an expensive build.
- For required reviewers or workers, check availability, access and existing quota where visible. Use the project's approved fallback if needed. Keep actual execution unverified until it succeeds.

## Act on the evidence

Reuse recent results for the same context. Recheck affected capabilities after changes to identity, network, runtime, dependencies or target. Give workers the relevant evidence and have them check differences in their own environment.

In the existing plan or handoff, state what worked, what failed and what remains unverified. Include the affected step and smallest authorized recovery. Pause only dependent work, continue independent steps and report optional gaps. After recovery, repeat the failed operation before claiming readiness.
