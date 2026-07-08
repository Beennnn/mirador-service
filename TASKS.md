# TASKS — iris-service-java

Open work only. Per `~/.claude/CLAUDE.md` rules : java-only items here ;
done items removed (use `git tag -l` for history).

---

## 🤔 To investigate

- **compat-matrix-weekly schedule produces 0-job pipeline** (DISABLED 2026-05-14, re-investigated 2026-05-18).
  Schedule ID `4253413` (recreated 2026-05-18, cron `0 4 * * 0`, var `RUN_COMPAT=true`).
  Triggered via `play` API or natural cron firing, the resulting pipeline
  consistently shows `status=failed` + `started_at=null` + `/jobs = []`,
  despite the same rule patterns working correctly on python's
  `mutmut-auth-monthly` schedule.

  ### 2026-05-18 deep-dive — 3 fix attempts, none worked

  Empirical proof that schedule context is the cause (not the rules) :
  - Manual API trigger with RUN_COMPAT=true at request time → 41-job
    pipeline including all 4 compat-* (pipeline [#2533830635](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533830635)).
  - Schedule `play` API trigger with same RUN_COMPAT=true on schedule
    vars → 0-job pipeline (pipelines [#2533826068](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533826068),
    [#2533926304](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533926304),
    [#2533931279](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533931279),
    [#2533933025](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533933025),
    [#2534005459](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2534005459),
    [#2534008347](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2534008347) — six back-to-back failed attempts).
  - Variables identical, source identical, only the trigger method differs.

  Attempts made (all merged on main except !318) :

  1. **!316 (drop AND condition)** — hypothesised the AND form
     `if: $CI_PIPELINE_SOURCE == "schedule" && $RUN_COMPAT == "true"` was
     short-circuiting in schedule context. Replaced with single-variable
     `if: $RUN_COMPAT == "true"` + `if: $CI_PIPELINE_SOURCE == "schedule"
     when: never` opt-out. Disproven : python's mutation-test uses the
     EXACT AND form and works (12-job schedule pipeline).

  2. **!317 (schedule-anchor sentinel)** — hypothesised that python works
     because its regular jobs have NO rules block (so they always run and
     anchor the schedule pipeline), while java's jobs all explicitly skip
     schedule. Added a `schedule-anchor` job in validate stage with
     `if: $CI_PIPELINE_SOURCE == "schedule" when: on_success` to provide
     the anchor. Disproven : the sentinel does NOT fire on schedule
     either — 0 jobs even with the unconditional anchor on main.

  3. **!318 (workflow when:always)** — hypothesised the workflow-level
     `- if: $CI_PIPELINE_SOURCE == "schedule"` needs explicit `when:
     always` + the trailing `- when: never` fallthrough needs removal
     (python's working workflow:rules doesn't have one). **Closed
     without merging** : the MR pipeline failed on the unrelated
     adr-drift job (submodule recursion bug — see below). Workflow rule
     fix never tested.

  Things ruled out (from this session + earlier) :
    - YAML anchor `<<:` vs `extends: .compat-job` (both produce 0 jobs).
    - Rule order / inline rule placement (mirrored python's pattern).
    - AND vs single-variable rule form (proven harmless via !316).
    - Sentinel anchor job (proven insufficient via !317).
    - `restrict_user_defined_variables=false` toggle (no change).
    - `ci_pipeline_variables_minimum_override_role` levels (no change).
    - Fresh schedule recreate (no change ; both 4248722 and 4253413).
    - Passing variables explicitly in the `play` API body (no change).
    - GitHub mirror drift (synced 2026-05-18, no change).

  4. **workflow when:always (2026-07-08, commit a029648)** — the last
     remaining hypothesis. Set the workflow-level schedule rule to
     `if: $CI_PIPELINE_SOURCE == "schedule" when: always` AND removed
     the trailing `- when: never` fallthrough (matching python's working
     workflow:rules shape exactly). Merged to main, schedule re-activated
     (active=true, RUN_COMPAT re-set to `true` explicitly), triggered via
     `play` API. **DISPROVEN** : pipeline [#2662841441](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2662841441)
     is STILL 0-job — `status=failed`, `started_at=null`, `/jobs=[]`,
     `yaml_errors=null`. Identical symptom to every prior attempt.

  ### CONCLUSION 2026-07-08 — confirmed GitLab platform bug, not our config

  All four workflow/rule hypotheses are now disproven. The 0-job
  schedule pipeline reproduces regardless of : rule form, anchor job,
  fallthrough presence, `when: always`. A manual trigger of the SAME
  ref+vars produces 41 jobs ; only the schedule source path fails. This
  is a GitLab-side defect in scheduled-pipeline creation, not a fixable
  `.gitlab-ci.yml` issue. The `when: always` change was left in place
  (harmless, matches python) but is NOT a fix. Schedule 4253413
  re-disabled (active=false) so it stops emitting a weekly red 0-job
  pipeline.

  UPSTREAM BUG FILED 2026-07-08 :
  [gitlab-org/gitlab#605371](https://gitlab.com/gitlab-org/gitlab/-/work_items/605371)
  — "Scheduled pipeline produces empty (0-job) pipeline while identical
  manual/API trigger produces full job set", cross-referencing the
  related reporting bug #573307. Contains the full empirical proof
  (41-job manual vs 0-job schedule) + the ruled-out list. NEXT STEP :
  watch that issue for triage / a fix ; keep the manual-trigger
  workaround until then.

  ### Workaround (still active)

  Use the manual "Run pipeline" button with `RUN_COMPAT=true` to fire
  the matrix. CORRECTION 2026-07-08 : pipeline [#2533830635](https://gitlab.com/iris-7/iris-service-java/-/pipelines/2533830635)
  did CREATE the 41 jobs (workaround valid for job creation) but its
  final status is `failed` and all 4 compat-* jobs ended `canceled` —
  the matrix has NOT been verified green via this path. Re-run the
  manual trigger and let the compat jobs finish before claiming green.
  Local equivalent verified green 2026-07-08 : `mvn clean verify -Dcompat`
  (800 tests) + `mvn clean verify -Dsb3` (after the
  SecurityConfigContextTest mvcHandlerMappingIntrospector fix shipped
  in MR !320). Note : compat/sb3 runs MUST start from a clean target/
  — the merged-sources overlay dirs don't purge stale files between
  profile switches (RestTestClient ghost-compile symptom).

  Likely upstream issue : adjacent to
  [gitlab-org/gitlab#573307](https://gitlab.com/gitlab-org/gitlab/-/issues/573307)
  — empty scheduled pipelines without error message. Worth filing a
  detailed bug report with the empirical proof above when bandwidth
  permits.

  Schedule currently disabled (active=false on schedule 4253413) ; the
  schedule-anchor sentinel from !317 stays in test.yml as a paper trail
  for the next investigation. The !316 fix (drop AND) was kept as a
  good-hygiene change even though it didn't fix the bug.

## 🚫 Blocked upstream

- (none currently)
