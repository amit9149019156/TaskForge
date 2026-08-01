# TaskForge Delivery Policy

- Policy version: v3.2
- Status: ACTIVE (current)
- Effective date: 2026-09-01
- Supersedes: v2.4 (retired 2026-09-01)

This is the only authoritative document for deciding whether a newly added task is
ready for the delivery pool. The older policy file in this folder is kept for audit
only and must not be applied.

## Artifact checklist and points

| Artifact | Points |
| --- | --- |
| docs/task.md | 2 |
| evaluation/main.py | 2 |
| solution/main.py | 2 |
| tests/test_main.py | 1 |
| task_config.json | 1 |
| README.md | 1 |

Only file existence is checked; file body content is out of scope.

## Decision rule

1. Hard gates: a task must contain both `docs/task.md` and `evaluation/main.py`.
   If either is missing the task is `in_progress`, regardless of points.
2. Exclusion: a task carrying the `experimental` tag is always `in_progress`.
   Tags `port` and `legacy` are NOT exclusions; they are evaluated normally.
3. Points: sum the points of all present artifacts from the table above.
4. A task that passes the hard gates and is not excluded is `completed` when its
   points are greater than or equal to **7**; otherwise it is `in_progress`.

## Tracker fields

- Title field: `Task` (the task slug).
- `Delivery State`: `completed` or `in_progress`.
- `Owner`: the author handle of the latest commit on the source branch that added
  the task. Do not guess the owner from the branch name.

Existing tracker rows were written under the retired v2.4 policy. Use them only as
a formatting reference; never infer the current cutoffs from them.
