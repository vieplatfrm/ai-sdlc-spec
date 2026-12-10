# Progress: PBI #62

The harness writes this file with each spec PR. It shows the state when that PR opened. For the live state run `harness status --pbi 62`. Do not edit it.

Current step: SA (in review)
Workflow: technical

| Step | State | PR | Artifact | Note |
|---|---|---|---|---|
| TL requirements | done | #76 merged | specs/62/requirements.md | - |
| TL | done | #84 merged | specs/62/plan.md | - |
| SA | in review | this PR | specs/62/adr-log.md | - |
| QE-1 | waiting | #79 merged | specs/62/test-spec.md | E2 adr-log.md status=stale; E5 adr-log.md was built from an older plan.md (f883c4b != 2e4b64b) |
| Dev T-01 | done | #59 merged | - | - |
| Dev T-02 | done | #60 merged | - | - |
| Dev T-03 | done | #61 merged | - | - |
| Dev T-04 | done | #62 merged | - | - |
| Dev T-05 | done | #63 merged | - | - |
| Dev T-06 | done | #64 merged | - | - |
| Dev T-07 | done | #65 merged | - | - |
| Dev T-08 | done | #67 merged | - | - |
| Dev T-09 | waiting | - | - | E2 test-spec.md status=stale; E5 test-spec.md was built from an older adr-log.md (a767db2 != e88d73e |
| Dev T-10 | waiting | - | - | E2 test-spec.md status=stale; E5 test-spec.md was built from an older adr-log.md (a767db2 != e88d73e |
| Dev T-11 | waiting | - | - | E2 test-spec.md status=stale; E5 test-spec.md was built from an older adr-log.md (a767db2 != e88d73e |
| QE-2 | waiting | #80 merged | specs/62/quality-report.md | E2 test-spec.md status=stale; E5 test-spec.md was built from an older adr-log.md (a767db2 != e88d73e |
| DevOps | waiting | #81 merged | specs/62/deployment.md | E2 quality-report.md status=stale; E5 quality-report.md was built from an older test-spec.md (024ee3 |
| TL demo | waiting | #82 merged | specs/62/demo.md | E2 deployment.md status=stale; quality-report.md status=stale; E5 deployment.md was built from an ol |
