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
**Pull Request:** [GitHub PR link, once opened]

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

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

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

[In your own words, what is broken or missing?]

**Expected Behavior**

[What should happen?]

**Current Behavior**

[What actually happens?]

**Affected Components**

[Which parts of the codebase are involved?]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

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

[Your analysis of the root cause: what is causing the issue, traced
to the files and functions involved.]

**Proposed Solution**

[High-level description of your fix approach, and what you are
deliberately NOT changing.]

**Implementation Plan**

1. [Modify file X to do Y]
2. [Add or change Z]
3. [Update tests]

[Record deviations here as they happen: what changed mid-build and
why. A recorded deviation is honest work; silent drift is not.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Testing Strategy

[What observable checks prove the fix: your reproduction steps re-run
against the built change (before and after), and the repo's own test
suite or checks with the outcome shown. "Tests pass" with nothing
observable named is not a strategy.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Implementation Notes

[A running log, added to as you work. Date each entry. What you
built, decisions you made when you made them, wrong turns included.]

**[Date]**

[Entry]

**[Date]**

[Entry]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Pull Request

**PR Link:** [GitHub PR URL when opened]

**PR Description:** [what the PR says; much of the content above
adapts into it]

**Maintainer Feedback:**

- [Date]: [feedback received, or "none yet"; silence is a normal
  state and costs you nothing]
- [Date]: [how you addressed it]

**Status:** [Awaiting review / Iterating / Merged / Closed. The
status is a fact you record, never a grade: the PR is graded as
opened.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Learnings and Reflections

**Technical Skills Gained**

[What you learned technically, named concretely.]

**Challenges Overcome**

[What was hard and how you solved it; point at the real events, the
Toolkit blocks above are full of them.]

**What I'd Do Differently Next Time**

[Reflection on your process.]

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- [Link to documentation that helped]
- [Discussion, issue, or post that helped]
