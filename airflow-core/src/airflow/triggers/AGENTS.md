<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

# Triggers — Agent Instructions

## Runtime verification

When you verify a change against a running Airflow, start it with the
[runtime verification skill](../../../../.agents/skills/airflow-runtime-verification/SKILL.md).
The skill defines the placeholders used below.

`airflow standalone` starts a triggerer alongside the scheduler, API server, and Dag processor.
Confirm it is healthy before triggering a Dag:

```bash
curl -s http://localhost:<web>/api/v2/monitor/health | grep -o '"triggerer":{[^}]*}'
```

Prove a triggerer or trigger change with a triggered Dag run that defers a task (for example using
`TimeDeltaTrigger` or `DateTimeTrigger`), following the
[Task SDK section](../../../../task-sdk/AGENTS.md#runtime-verification) to deploy and trigger the
Dag:

```bash
curl -s "http://localhost:<web>/api/v2/dags/<dag_id>/dagRuns/<dag_run_id>/taskInstances"
```

Verify that the task moves through `deferred` and completes with `success`, and inspect the trigger
output in `files/verify/<run>/standalone.log` and the task instance log. Do not rely only on
`airflow dags test` without `--use-executor`, as it runs triggers in-process rather than in the
triggerer service.

This instance runs a single triggerer process with `InProcessExecutionAPI`, so it cannot verify
multi-triggerer high-availability assignment, `--capacity` scaling, triggerer token checks in
`security.py` (see the
[Execution API section](../api_fastapi/execution_api/AGENTS.md#runtime-verification)), or
provider triggers that require an external service. Say so in the report and rely on unit tests for
those paths.
