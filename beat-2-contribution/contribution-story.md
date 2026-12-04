# Contribution: bug(metrics): populate account counts and expose availability for alerting

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Smit Patel
**GitHub Username:** ssmitpatel
**Issue:** https://github.com/Soju06/codex-lb/issues/2426
**Pull Request:** https://github.com/Soju06/codex-lb/pull/2765

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Built issue-scout on my unit 1 rubric and fixed what its first scan got wrong (2026-11-30)**

I installed the scout over my unit 1 skill and wrote a search strategy from my fit profile: four `gh search issues` queries (RAG libraries, FastAPI/SQLAlchemy, pytest bugs) and six ranking rules. The first scan graded five issues and accepted one, a honeymind test task that `github-actions[bot]` wrote in a 2-star repo where no issue had a human reply. The other four, two llama_index bugs and two chroma bugs, failed `unclaimed` because each already had an open PR. After a Docker bug ranked third, I made my avoid-list filter read titles as well as labels, and I changed `maintainer-active` so a bot-written issue also needs a human maintainer reply.

**Unit 6: Installed the voice guard and wrote CLAUDE.local.md for codex-lb (2026-11-30)**

I merged my three voice-guide copies into one file, added Upstream rules for claims, questions, and pings, and installed the guard hook, which calls `python -X utf8` because `python3` on my Windows machine is only the Microsoft Store stub. The guard's first real check stopped my claim with "the check could not run (claude exited 1)": the `claude` CLI it calls had an expired login, and once I logged it back in the claim posted with `[hook] pass`. For the memory file, the template says to drop the `@AGENTS.md` import when a repo ships both CLAUDE.md and AGENTS.md. codex-lb's CLAUDE.md is a symlink that checks out on Windows as a 9-byte file reading "AGENTS.md", so I kept the import, since it's the only way the maintainers' rules load on my machine.

**Unit 7: Installed the ship-gate, wrote a seven-check manifest, and passed it twice on my branch (2026-11-30)**

The installer added the hook as `python3 "C:\Users\..."`, and `python3` on my machine is the Microsoft Store stub, so the ship-gate would never have run; I changed the command to `python -X utf8` with a forward-slash path, the same fix as my voice guard. Writing the manifest showed that two of codex-lb's own checks, the full `ty check` and the full unit suite, fail on unchanged `main` on Windows because of `uvloop` and `fcntl`, so I moved them to the second table with the date and reason and used a `ty` run narrowed to my files plus CONTRIBUTING's focused-test command instead. The first run by hand passed all seven checks and every pr-precheck check, but pr-precheck noted that my AI line listed every task and that `plan.md` didn't record my switch from a stubbed session to the real test database. I fixed both, and the second run passed as well.

**Unit 8: Wrote my PR monitor playbook from codex-lb's real response times and answered CodeRabbit with it (2026-12-01)**

I set the nudge threshold at 21 quiet days after measuring five recent outside-contributor PRs, which waited 0.3, 4.2, 18.1, 18.8, and 44.5 days for a first maintainer response. The monitor's first full run read CodeRabbit's failed "Linked Issues" check and drafted a reply that declined to add the availability gauge and offered to switch `Fixes #2426` to `Refs #2426`. I didn't post it as drafted: CONTRIBUTING.md says partial cover must use `Refs`, so I made that change instead of offering it, rewrote the reply in my own words, and posted it through the voice guard. The guard also stopped my updated PR description once, for describing the known-limit check instead of pasting its output, so I pasted the output.

---

## Why I Chose This Issue

My scout's own scan didn't find this issue. Its four queries returned 344 issues, and it graded the top five but accepted only one: a test task a bot had written in a 2-star repo where no issue had a human reply. The llama_index and chroma bugs it ranked highest already had open PRs. So I went to the AI301 Issue Selection site, filtered to Python bugs, and checked each one on GitHub before grading, because the list was stale (only 19 of 85 were still free). The scout graded three picks in direct mode and accepted all three. Soju06/codex-lb#2426 fit me best. After the unit 6 scope patch it was still accepted, with a "moderate" difficulty note: the gauge's file and line are named, but I have to find the account-cache refresh myself.

I picked it because it's the kind of work my profile says I want more of, Python backend code in a real service. codex-lb is a FastAPI app with about 3.4k stars, and its main branch got 11 commits on the day I claimed the issue. The bug has a named file and a wrong behavior I can show, and the owner already wrote "A PR is welcome" and said how to fix it. I want to learn how a project like this expects observability changes to land, which here means an OpenSpec change and a regression test that checks the scraped metric.

The scout did its main job, rejecting issues someone had already claimed, but it missed a few things. Its first accept was a bot-generated issue, which is why `maintainer-active` now has a bot-opener clause. A Docker issue slipped past my avoid-list because that filter only read labels; it checks titles now too. It also had no way to know the course site's list was stale, so I checked every pick with `gh` myself before grading it.

Claim comment: https://github.com/Soju06/codex-lb/issues/2426#issuecomment-7299581071

**Toolkit**

- Tool: issue-scout, with my search strategy and my unit 1 rubric. I ran one scan, graded three Issue Selection site picks in direct mode, and re-graded them after the unit 6 scope patch.
- What it produced: scan 1 graded five issues and accepted one (aprameyak/honeymind#4). codex-lb#2426 came from the direct grade, where all five required checks passed; after the patch its difficulty note was "moderate" because the gauge's file and line are named but the account-cache refresh is mine to find.
- Difficulties: its first accept was a bot-written issue in a 2-star repo, a Docker issue got past my avoid-list because filter 4 only read labels, and my rubric only counts OWNER, MEMBER, or COLLABORATOR as maintainers, which misses people whose org membership is private (nomnom's offbyone and chroma's founders show up as CONTRIBUTOR).
- What changed: filter 4 reads titles now, `maintainer-active` needs a human maintainer reply when a bot opened the issue, and the unit 6 patch replaced `scope-bounded` with `scope-feasible` plus a difficulty note. I logged the maintainer-definition problem but haven't changed it yet.

---

## Understanding the Issue

**Problem Description**

codex-lb declares a Prometheus gauge, `codex_lb_accounts_total`, with a `status` label and exports it, but no code ever sets a value on it. Operators who want an alert when the account pool runs low have nothing to alert on, and the Account Status panel in the project's own Grafana dashboard stays empty.

**Expected Behavior**

A scrape of the metrics port shows one `codex_lb_accounts_total{status="..."}` sample per account status, holding the number of accounts in that status right now, for example `codex_lb_accounts_total{status="active"} 2.0`.

**Current Behavior**

The scrape shows only the `# HELP` and `# TYPE` lines for `codex_lb_accounts_total` and no samples, both with an empty pool and with five accounts in four statuses (my reproduction below).

**Affected Components**

`app/core/metrics/prometheus.py` declares the gauge (line 129). `app/modules/proxy/account_cache.py` holds `RoutingAvailabilityCache.refresh_from_db()`, which already loads every account's status, and `app/main.py` runs that refresh at startup and on every `account_routing` bump. `deploy/helm/codex-lb/dashboards/codex-lb.json` reads the metric, and the requirement for it belongs in `openspec/specs/proxy-runtime-observability/`.

**Toolkit**

- Tool: Claude Code with my CLAUDE.local.md loaded. I used it for one scoped read of `app/core/metrics/` and `app/modules/proxy/account_cache.py` instead of mapping the whole repo.
- What it produced: the four answers above, plus the finding that `refresh_from_db()` already reads every account's status at startup and on each `account_routing` bump.
- Difficulties: the owner's "existing account-cache refresh" could mean two caches, `AccountSelectionCache` or `RoutingAvailabilityCache`, so I had to read both to see that only the routing one loads the whole pool. I also found that the load balancer writes `rate_limited` and `quota_exceeded` without an `account_routing` bump.
- What changed: I added both findings to CLAUDE.local.md so later sessions start from them.

---

## Reproduction Process

**Environment Setup**

Windows 11 Pro (10.0.26200.9974) with Git Bash, Python 3.13.7 through uv 0.9.2. I forked Soju06/codex-lb to ssmitpatel/codex-lb, cloned it, added the original as `upstream`, and worked on `main` at `a65294a2` (`version = "1.25.0-beta.9"`). Setup was one command, `uv sync --all-extras --dev --frozen`, which also installs the `metrics` extra (prometheus-client 0.26.0). After that, `uv run pytest tests/unit/test_metrics.py -q` gave 11 passed. Each run used a throwaway data dir (`CODEX_LB_DATA_DIR`), the default SQLite backend, and a single process.

Challenges: the metrics port only exists when `CODEX_LB_METRICS_ENABLED=true`. I found that by reading `app/main.py`, and later saw it's also listed in `docs/reference/settings.md`. To get accounts without real ChatGPT logins, I wrote a small seed script that inserts `Account` rows with dummy tokens encrypted by the data dir's own `TokenEncryptor`. I also turned off usage refresh and the model registry so those fake accounts wouldn't trigger calls to OpenAI.

**Steps to Reproduce**

1. Search for a producer, as the issue does: `grep -rn "accounts_total" app tests` shows only the declaration (`prometheus.py:129-130`), the no-prometheus fallback (`:474`), and the export (`:543`).
2. Start the server with metrics on: `CODEX_LB_DATA_DIR="$R/data" CODEX_LB_METRICS_ENABLED=true CODEX_LB_METRICS_PORT=9091 CODEX_LB_USAGE_REFRESH_ENABLED=false CODEX_LB_MODEL_REGISTRY_ENABLED=false uv run codex-lb --host 127.0.0.1 --port 2456`, then `curl -s http://127.0.0.1:9091/metrics | grep codex_lb_accounts_total`.
3. Stop the server, seed five accounts in four statuses (`uv run python seed_accounts.py`: 2 active, 1 rate_limited, 1 paused, 1 deactivated), start it again the same way, and scrape again.
4. Observed result: both scrapes show only `# HELP codex_lb_accounts_total Total accounts by status` and `# TYPE codex_lb_accounts_total gauge`, with no samples. The expected result was one sample per status, such as `codex_lb_accounts_total{status="active"} 2.0`.

**Reproduction Evidence**

- **Commit showing reproduction:** none (the repro needs no change to codex-lb; the seed script is shown in my repro report)
- **Screenshots/logs:** scrape with the five seeded accounts:

  ```
  $ curl -s http://127.0.0.1:9091/metrics | grep codex_lb_accounts_total
  # HELP codex_lb_accounts_total Total accounts by status
  # TYPE codex_lb_accounts_total gauge
  ```

  The same scrape has a working gauge, so the endpoint itself is fine:

  ```
  # TYPE codex_lb_cap_partition_replicas gauge
  codex_lb_cap_partition_replicas 1.0
  ```

  Seed counts before the second run and again while it was up (unchanged):

  ```
  accounts in db: status=active count=2
  accounts in db: status=deactivated count=1
  accounts in db: status=paused count=1
  accounts in db: status=rate_limited count=1
  ```

- **My findings:** The bug is real on current `main`: the gauge is registered and exported but never set, whether the pool is empty or has five accounts. That also leaves the project's own Helm Grafana dashboard with an empty panel, because `deploy/helm/codex-lb/dashboards/codex-lb.json` (around line 352) queries `codex_lb_accounts_total{namespace="$namespace"}`. From reading the code (I haven't run this part yet): the owner's "existing account-cache refresh" looks like `RoutingAvailabilityCache.refresh_from_db()` in `app/modules/proxy/account_cache.py`, which already reads `select(Account.id, Account.status)` at startup and on every `account_routing` bump, so it has the per-status counts the gauge needs.

**Toolkit**

- Tool: repro-check, my unit 2 skill, now with the staff's real-repo scope.md. I graded the claim on its own before posting it, then the claim and repro report together.
- What it produced: the claim-only grade was accept. The first full grade was reject: `steps-followable` failed ("populated case depends on seed_accounts.py, which is only described") and `outcome-honest` failed because my "statuses are unchanged" line had no output under it. The second full grade was accept, with every required check and the preferred `template-fields` passing.
- Difficulties: the first full grade caught two gaps I had missed. I had described the seed script instead of showing it, and I said the statuses hadn't changed without pasting the counts. Separately, my unit 2 `claim-no-overpromise` check fails a claim that "gives a timeline", but the unit 6 claim has to say when I'll report back. I read "timeline" as a fix timeline, which the check's own examples support, but the wording is ambiguous.
- What changed: I put the seed script inline (checked it matches the file that ran), pasted the step 5 output, and added the bug form's client and model fields. In my voice guide I reworded "No fix, no PR, no date" so a date for posting findings is allowed, and I'd reword `claim-no-overpromise` to say "a timeline for a fix".

---

## Solution Approach

**Analysis**

`accounts_total` is created in `app/core/metrics/prometheus.py` (line 129) and listed in `__all__` (line 543), but nothing calls `.labels(...).set(...)` on it: `grep -rn accounts_total app tests` finds only the declaration, the no-prometheus fallback, and the export. The data the gauge needs already passes through `RoutingAvailabilityCache.refresh_from_db()` in `app/modules/proxy/account_cache.py`, which runs `select(Account.id, Account.status)` and keeps the result as a `{account_id: status}` snapshot. `app/main.py` calls it once at startup (around line 662) and registers it as the `account_routing` invalidation callback (around line 591). From reading the code (not run yet), the account service, account deletion, OAuth, and settings paths all call `propagate_account_routing_change()`, so it should run again whenever an account is paused, reactivated, deleted, or re-authenticated.

**Proposed Solution**

At the end of `refresh_from_db()`, count the snapshot by status and set `accounts_total{status}` for every `AccountStatus` value. Statuses with no accounts get 0, so a status that empties drops to 0 instead of keeping its last value. The update is guarded the way the rest of the code guards metrics (`PROMETHEUS_AVAILABLE and accounts_total is not None`), so nothing changes when the `metrics` extra isn't installed. An OpenSpec change adds the requirement under `proxy-runtime-observability`.

I'm leaving these alone: routing behavior and `is_unavailable()`, the gauge's declaration and its multiprocess mode, the Grafana dashboard, and the optional availability gauge from the owner's comment. I asked about that gauge in my claim and haven't had an answer, so it can be a follow-up.

Open question, from reading the code and not yet run: the load balancer seems to write `rate_limited` and `quota_exceeded` through `update_status` without an `account_routing` bump. If that's right, those two counts only update at the next bump or restart. I'll check it on the branch, say what I find in the PR, and ask whether they want a periodic refresh.

**Implementation Plan**

1. Create the branch `fix/accounts-total-gauge` from `upstream/main`.
2. Add `openspec/changes/populate-accounts-total-gauge/` with `proposal.md`, `tasks.md`, and a spec delta that adds the requirement to `proxy-runtime-observability`. Validate it with `npx --yes @fission-ai/openspec@1.16.0 validate populate-accounts-total-gauge --strict` and `validate --specs`, the version CI uses.
3. In `app/modules/proxy/account_cache.py`, add a small helper that sets `accounts_total` from a snapshot, and call it at the end of `refresh_from_db()`.
4. Add `tests/unit/test_account_cache_metrics.py` with four tests: per-status counts from a stubbed session, a status that empties dropping to 0, the value read from the real Prometheus registry with `REGISTRY.get_sample_value` (the same value a scrape returns), and a no-op when the client is missing.
5. Verify through the `/metrics` scrape the way the owner asked, with an empty pool and a populated pool: re-run my reproduction on the branch. With no accounts, the scrape should show `codex_lb_accounts_total` with a 0 for every status. With the five seeded accounts, it should show `{status="active"} 2.0`, `{status="rate_limited"} 1.0`, `{status="paused"} 1.0`, `{status="deactivated"} 1.0`, and 0 for `quota_exceeded` and `reauth_required`. On `main` both scrapes show no samples.
6. Run the manifest checks, and save the before and after output in `test_evidence.md`.

Deviation (2026-11-30): step 4 planned four tests on a stubbed session. I wrote five tests against the repo's real test database instead, using the `db_setup` fixture other unit tests use, because a stub would have had to fake several internals of `close_session()`. The fifth test is the empty-pool case the owner asked about. The PR description lists all five.

**Toolkit**

- Tool: plan-check, my unit 3 skill, now with the staff's real-repo scope.md. I graded plan.md and plan-comment.md together before building anything.
- What it produced: run 1 rejected the package on `comment-follows-thread`, because the owner had asked to "Verify through the `/metrics` scrape with an empty pool and a populated pool" and neither my plan nor my comment mentioned it. It also failed the preferred `unknowns-labelled` check, since two things I had only read in the code were written as facts. Run 2 accepted.
- Difficulties: every earlier read of the owner's comment had been cut off by my own scripts, so I missed its last sentence until the procedure made me list every maintainer direction. My procedure also assumes a posted repro comment, which the wild rules keep off the thread, so I pointed it at my story's repro section by hand.
- What changed: plan step 5 now names the empty-pool and populated-pool scrapes with the exact samples I expect, the code-reading claims are labeled, and the comment says how I'll verify. I'd add one line to procedure.md saying where repro evidence lives when the repro isn't posted.

---

## Testing Strategy

Two observable checks show the fix works.

The first is my reproduction, re-run on the branch the way the owner asked: scrape `/metrics` with an empty pool and with the five seeded accounts. On `main` both scrapes show only the `# HELP` and `# TYPE` lines. On the branch the empty pool reports `0.0` for all six statuses, and the populated pool reports this:

```
codex_lb_accounts_total{status="active"} 2.0
codex_lb_accounts_total{status="rate_limited"} 1.0
codex_lb_accounts_total{status="quota_exceeded"} 0.0
codex_lb_accounts_total{status="paused"} 1.0
codex_lb_accounts_total{status="reauth_required"} 0.0
codex_lb_accounts_total{status="deactivated"} 1.0
```

The second is the repo's own checks. My new test reads the gauge from the real Prometheus registry, which is what the scrape serves. On `main` it fails with `AssertionError: assert None == 2.0`, and on the branch it passes along with four other new tests (`5 passed in 1.95s`). The focused tests around the metrics module and the routing cache gave `95 passed in 14.04s`. Ruff, the five architecture scripts, OpenSpec strict validation (`Change 'populate-accounts-total-gauge' is valid`), and `ty` on the changed files all pass. The full `ty check` and the full unit suite fail on unchanged `main` on Windows because of Linux-only modules, so I left those to CI and said so in the PR.

**Toolkit**

- Tool: the ship-gate's manifest (`ship-manifest.md` in my clone), plus the seed script from my reproduction for the before and after scrapes.
- What it produced: a manifest of seven checks taken from CONTRIBUTING.md, the Makefile, and the CI workflow, all passing on the branch, and a second table with two dated exclusions.
- Difficulties: on Windows the full `ty check` fails on `main` with 14 diagnostics from `fcntl`, `os.fork`, and `uvloop`. The full unit suite stops at collection on `uvloop` and `fcntl`, and with those two files skipped it stalled at 17% with many failures. The ship-gate also runs each row through `cmd.exe`, so I couldn't use shell-only syntax in a row.
- What changed: I narrowed `ty` to the changed files with `--python-platform linux`, used the focused-subset command CONTRIBUTING.md gives for tests, and moved the two full runs to the second table with the date and the reason instead of dropping them.

---

## Implementation Notes

**2026-11-30, reproduction and claim**

Claimed #2426 after the voice guard passed my claim. Reproduced on `main` at `a65294a2` with an empty pool and five seeded accounts: no samples either time. Writing the seed script took the longest, because accounts need tokens encrypted with the data dir's own key.

**2026-11-30, plan**

The owner said to populate the gauge from "the existing account-cache refresh". There are two caches in `account_cache.py`, and only `RoutingAvailabilityCache.refresh_from_db()` loads the whole pool, so that's where the fix goes. Plan-check rejected my first plan because I'd missed the owner's ask to verify through the scrape with an empty and a populated pool; I added it and plan-check accepted.

**2026-11-30, build**

Branch `fix/accounts-total-gauge` from `upstream/main`. Wrote the OpenSpec change first. Strict validation failed on a single warning (requirement text over 500 characters), so I split it into two requirements. The code change is one helper and one call: 17 lines added and 1 removed. I first had a guard assert in the registry test, then removed it so that on `main` the test fails on the missing value (`assert None == 2.0`) instead of a missing attribute. Ruff caught a 133-character line in the test; `ruff format` fixed it.

**2026-11-30, verification**

Scraped the branch with an empty and a populated pool and got the samples the plan predicted. Then I checked the open question from the plan: I changed one account to `rate_limited` in the database without a routing bump, and 20 seconds later the gauge still showed the old counts. That's now a stated limit in the PR instead of a guess. Git Bash made it look like my commits had CRLF line endings; counting raw bytes in Python showed they're LF, the same as upstream.

**2026-12-01, pull request**

Opened https://github.com/Soju06/codex-lb/pull/2765 through Claude Code. The voice guard passed the description, and the ship-gate ran in full again because my last pass had expired, then passed. CI is waiting for a maintainer to approve workflow runs for a first-time contributor. Then I posted a short update on #2426 that links the PR, which keeps the promise in my claim to report back by Thursday: https://github.com/Soju06/codex-lb/issues/2426#issuecomment-7307196032

**2026-12-01, review response**

CodeRabbit's review failed the "Linked Issues" check because my PR said `Fixes #2426` while doing only half of the issue. My own pr-precheck had passed `repo-asks-met`, so this was a rule I'd missed: CONTRIBUTING.md says to use `Refs #N` for partial cover. I changed the description to `Refs #2426`, checked that GitHub no longer links the PR as closing the issue, and posted a reply through the voice guard.

**Toolkit**

- Tool: Claude Code with my CLAUDE.local.md loaded, plus the OpenSpec CLI through `npx` and the repo's pytest setup.
- What it produced: the change in `app/modules/proxy/account_cache.py`, the new `tests/unit/test_account_cache_metrics.py`, and the `populate-accounts-total-gauge` OpenSpec change, in two commits (`docs(openspec): ...` and `fix(proxy): ...`).
- Difficulties: OpenSpec strict mode treats a length warning as a failure, ruff's 120-character limit caught a test line, and Git Bash showed CRs in committed files that weren't there.
- What changed: split the spec requirement in two, reformatted the test, and checked line endings with a byte count instead of trusting the shell output.

---

## Pull Request

**PR Link:** https://github.com/Soju06/codex-lb/pull/2765

**PR Description:** Title: "fix(proxy): set codex_lb_accounts_total from the routing snapshot refresh". The description follows the repo's PR template. It says what changed (a helper called at the end of `RoutingAvailabilityCache.refresh_from_db()` that sets `codex_lb_accounts_total{status}` for every status, with 0 for empty ones and no effect without `prometheus_client`), lists the five new tests and the OpenSpec change, and links the issue with `Fixes #2426`. It shows the owner's requested check: the `/metrics` scrape on `main` and on the branch, with an empty pool and with five accounts, plus the new test failing on `main` with `assert None == 2.0` and passing on the branch, and every repo check I ran. It says plainly that the full type check and the full unit suite fail on unchanged `main` on Windows, so CI covers them. It also reports the limit I tested, that load-balancer status writes only show up at the next routing bump, and asks whether the maintainers want a periodic refresh. It ends with one line on how I used Claude Code.

**Maintainer Feedback:**

- 2026-12-01: CodeRabbit, the repo's automated reviewer, failed its "Linked Issues" pre-merge check. My PR said `Fixes #2426`, but #2426 also asks for an availability gauge, which the PR leaves out. No human maintainer has reviewed yet, and CI is waiting for a maintainer to approve workflow runs for a first-time contributor.
- 2026-12-01: I changed the PR description to `Refs #2426` and said it's partial cover, as CONTRIBUTING.md asks, and replied in the thread that the owner's comment made the gauge optional and that I'll add it if they want it in this PR: https://github.com/Soju06/codex-lb/pull/2765#issuecomment-7307331086
- 2026-12-02: Komzpa, a maintainer, approved the CI runs. They failed on a Postgres test that `main` itself had broken and on the contributors-list check. He then pushed two commits to my branch: a merge of `main` with the Postgres fix (90202b66) and one adding me to the contributors list for code, test, and docs (f5fed479). CI is re-running on the new head.
- 2026-12-04: A new contributor entry on `main` conflicted with mine in the contributors list. I merged `main` into my branch, kept both entries, and pushed. Komzpa then merged the PR into `main` as one squash commit (a28e25b0) after all CI checks passed. The fix is in the v1.25.0-beta.10 release PR, and #2426 stays open because the availability gauge is still unsolved.

**Status:** Awaiting review

**Toolkit**

- Tool: the ship-gate, a hook that runs my manifest's checks and then my unit 4 pr-precheck before `gh pr create`. I ran it twice by hand, and the hook ran it a third time when I opened the PR.
- What it produced: three PASS verdicts with all seven manifest checks and all eight pr-precheck checks passing. The hook's run was a full re-check, because my earlier pass was more than 30 minutes old by the time I opened the PR.
- Difficulties: the installer wrote the hook as `python3`, which is only the Microsoft Store stub on my machine, so the gate would never have run. On its first pass pr-precheck also noted two problems the verdict didn't block on: my AI line listed every task Claude did, and `plan.md` didn't record that my tests moved from a stubbed session to the real test database.
- What changed: I changed the hook command to `python -X utf8` with an absolute path, recorded the test deviation in `plan.md` and in my Solution Approach, and shortened the AI line to the one I used in unit 4.

---

## Learnings and Reflections

**Technical Skills Gained**

I learned how a labeled Prometheus gauge gets its samples and how to test the value a scrape returns by reading it from the real registry with `REGISTRY.get_sample_value`, instead of trusting a fake gauge. I wrote my first OpenSpec change, with MUST requirements and scenarios, and found out that strict validation fails on a requirement over 500 characters. I also learned to run a real FastAPI service from source with uv, seed its SQLite database through the app's own models and encryption key, and scrape its metrics port. Reading `account_cache.py` taught me to trace what actually triggers a cache refresh (startup and `account_routing` bumps) and what doesn't (the load balancer's status writes), and to test that kind of claim live instead of trusting my reading.

**Challenges Overcome**

Windows caused most of the friction. `python3` is only a Microsoft Store stub, so both the voice guard and the ship-gate hooks had to call `python` instead. The repo's CLAUDE.md is a symlink that checks out as a 9-byte text file, and the full type check and unit suite fail on unchanged `main` because of Linux-only modules, so my manifest runs narrower checks and lists the full runs as dated exclusions. The voice guard couldn't post my claim until I logged the `claude` CLI back in. On the code side, the owner's "account-cache refresh" matched two classes, and I had to read both to find the one that loads the whole pool. Two of my own tools caught things I'd missed: plan-check flagged the owner's verification ask, which my scripts had cut off, and repro-check flagged a seed script I had described but not shown.

**What I'd Do Differently Next Time**

I'd start on time. I did units 5 to 8 weeks after their deadlines, and by then most issues on the course site were already claimed (19 of 85 were still free). I'd read every maintainer comment in full before planning, instead of through output my own scripts truncated. I'd check the repo's issue-linking rule as soon as a PR covers only part of an issue, and I'd add `Fixes` versus `Refs` to my pr-precheck's `repo-asks-met` check, since CodeRabbit caught it and my own tool didn't. I'd also set up WSL so I could run the repo's full test suite locally instead of leaving it to CI.

---

## Resources Used

- codex-lb's [CONTRIBUTING.md](https://github.com/Soju06/codex-lb/blob/main/.github/CONTRIBUTING.md): the merge gates, the OpenSpec rule, the focused-test command my manifest uses, and the `Refs #N` rule for partial cover.
- codex-lb's [AGENTS.md](https://github.com/Soju06/codex-lb/blob/main/AGENTS.md): it says OpenSpec is a hard gate for operator-contract changes and that bug fixes need tests at the failing product path.
- The owner's comment on [#2426](https://github.com/Soju06/codex-lb/issues/2426), which named the account-cache refresh as the place to fix it and asked for verification through the `/metrics` scrape with an empty and a populated pool.
- The existing OpenSpec change `openspec/changes/add-responses-terminal-delivery-trace/`, which I used as the model for my proposal and spec delta format.
- `tests/unit/test_downstream_delivery.py` in codex-lb, where I found the `REGISTRY.get_sample_value` pattern for testing a real Prometheus metric.
- CodeRabbit's review on [#2765](https://github.com/Soju06/codex-lb/pull/2765), which caught the `Fixes` versus `Refs` problem.
