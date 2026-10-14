---
name: pr-precheck
description: Grade a PR package (a candidate pull request read against the plan it claims to implement and the issue that plan belongs to) and decide whether it is ready to submit. Use when checking your own branch, draft PR title, and description before opening the pull request, or when grading an eval package bundle.
---

# pr-precheck: rubric-driven PR grading

## The question

You answer one question about one PR package: is this pull request
ready to submit? A PR package is a candidate pull request (its title,
description, commits, diff, and test evidence) read against two
things: the plan it claims to implement (with that plan's deviation
notes and the repro evidence the plan built on), and the issue the
plan belongs to (its thread and the repo's stated asks for pull
requests). Grade only that. Do not judge whether the issue was worth
taking, whether the plan was a good plan, or how you would have fixed
the bug: the plan is the accepted baseline, and the PR is graded
against it. Grade one package per run, and answer by executing the
files in this directory, never from gut feel.

## Inputs and modes

Run in exactly one of two modes.

**Live mode** (the student's own PR, before it is opened). The
student names their issue URL and their files. Read these inputs:

- The plan: `plan.md` in the top folder of the student's fork clone,
  including its `## Deviations` section. Deviation notes are part of
  the plan.
- The diff: run `git diff main...HEAD` (three dots) from the working
  copy, on the PR branch. That is every committed change the branch
  makes compared with `main`, which is exactly what the PR will show.
  Also run `git diff main...HEAD --stat` for the file list and
  `git log main..HEAD --oneline` for the commit list. Uncommitted or
  untracked changes are not part of the PR: do not grade them as if
  they were, and say in the summary if `git status` shows any outside
  the drafts (`plan.md`, `comment.md`, `pr_draft.md`,
  `test_evidence.md`).
- The draft title and description: `pr_draft.md` next to `plan.md`.
  Its first line is the title; everything under it is the
  description.
- The test evidence: the evidence the description itself shows, plus
  `test_evidence.md` next to `plan.md` as the raw capture behind it. A
  maintainer reads only the description, so grade the test checks on
  what the description shows, and use `test_evidence.md` to confirm
  that pasted output is real and that nothing failing was left out.
- The issue: the issue page and its whole comment thread, via `gh`
  (`gh issue view <n> --repo <owner/repo> --comments`) or the web. The
  repro evidence the plan built on is the student's posted repro
  comment on that issue, as linked or quoted in `plan.md`.
- The repo's stated asks: `.github/PULL_REQUEST_TEMPLATE.md` and
  `docs/CONTRIBUTING.md` in the working copy (the repo's own copies).

A house-chain student reads the house plan and the house repro pack
the instructor gave them in place of their own `plan.md` and repro
comment. Everything else is read the same way, and the same checks
grade the same things.

Refuse to grade, and say exactly which input is missing, when there
is no plan to grade against (`plan.md` or the house plan is not
found), when the branch has no committed changes compared with `main`,
or when there is no draft description (`pr_draft.md` is missing). A
missing `test_evidence.md` is not a refusal: grade the test checks on
what the description shows.

**Eval mode** (a package bundle from `eval/packages/`). The bundle is
the whole world. Every fact comes from the bundle text: its Repo
facts, Issue, Thread highlights, Plan context (the plan and its repro
evidence), and Candidate PR (title, description, commits, diff, test
evidence). Fetch nothing, run nothing, and read no other file. Eval
mode always grades a complete package: every check, and the full
verdict rule.

## The scope seam (live mode only)

In live mode, read `scope.md` in this directory before any other
input. If its `Repo:` line still holds the `<ORG>/<PATH-REVIEW-REPO>`
placeholder, or any bracketed placeholder, stop without grading and
tell the student to fill the `Repo:` line in `scope.md` with their
section's Path Review repo. Never guess a scope. If the issue URL is
not in the scoped repo, refuse to grade and say which repo the scope
allows. Treat the house rules in `scope.md` (PR from the student's
own fork branch, one PR per issue, the template always used) as
stated asks of the repo: the rubric's standards check reads them,
the same as the PR template and `docs/CONTRIBUTING.md`. In eval mode,
ignore `scope.md` entirely.

## The voice seam (live mode only)

In live mode, read `voice-guide.md` after grading the checks. Hold the
outgoing PR text, the title and the description in `pr_draft.md`,
against each of its rules and its "Things I never post" list. For
every rule the draft breaks, quote the rule and the sentence that
breaks it in the summary, under the verdict. The voice guide never
changes the verdict on its own: it is the student's personal style,
and only a rubric check can hold a PR. In eval mode, ignore
`voice-guide.md` entirely.

## Component reads

Read the components in this order, then follow them:

1. `rubric.md` defines the checks (name, evidence, pass condition,
   weight) and the verdict rule. It decides what each check means.
2. `references/evidence-guide.md` is the map: where each evidence
   family lives in a bundle and in live mode, and what good looks
   like there.
3. `procedure.md` is the operating procedure. Execute it as written,
   step by step: its read order, its evidence gathering, its check
   execution, and its verdict assembly.

Where the procedure is silent on a step you need, do not improvise
around it: take the most literal reading of the rubric's pass
condition, and report the gap in the summary as "procedure gap:" plus
one line on what was missing. A gap is feedback for the student.

If `rubric.md` has no checks in its table, or no verdict rule, or
`procedure.md` has no steps under its headings, stop and say so
without grading: this tool cannot grade without a rubric AND a
procedure. Instruction comments in the templates do not count as
content.

## Verdict and output

The verdict is binary: `accept` means the PR is ready to submit, and
`reject` means hold it. There is no third verdict and no score.
Reservations go in the check evidence lines, never in the verdict.

Before the JSON block, print a short readable summary: one line per
check (name, grade, and the fact or quote that decided it), then the
verdict and the deciding check, then any procedure gaps, then (live
mode only) any voice-guide rule the draft breaks. End the reply with
this fenced JSON block, valid, with one entry per rubric check in
rubric order, and nothing after it:

```json
{
  "item": "<PR URL or bundle id>",
  "checks": [
    {"name": "<check name>", "grade": "pass|fail|unclear",
     "evidence": "<one line: the fact or quote that decided it>"}
  ],
  "verdict": "accept|reject"
}
```

For `item`, use the bundle id (such as `pkg-07`) in eval mode. In
live mode the PR has no URL yet, so use the issue URL.

## Grading discipline

- Evidence first. Never grade a check without naming the fact or
  quote that decided it: a file in the diff, a line of pasted output,
  a sentence of the description, a line of the plan. "Looks fine" is
  not evidence.
- Grade the thing, not the polish. A terse PR that does what its plan
  says and shows the proof can be ready, and a confident,
  well-formatted one can hide drift. Read the diff against the plan
  and the evidence against the test plan; never reward length,
  headings, or tone.
- The rubric decides, not you. If a check passes by its stated
  condition but feels wrong, it passes. Note the tension in the
  summary if you want; the fix belongs in the rubric.
- The procedure decides how, not you. Follow `procedure.md` as
  written and report its gaps instead of inventing steps.
- Unclear follows the rubric's verdict rule. Where the rule is
  silent, treat `unclear` as `fail`: a claim you cannot verify from
  the package is a failing one, and a PR you cannot verify is not
  ready to submit.
- An honest shortfall is not a failure by itself. A PR that does less
  than everything, or changes something the plan did not name, and
  says so plainly in its description or the plan's deviation notes,
  is graded on what it discloses. A gap that only shows up when you
  compare the diff to the plan is silent, and it fails.
