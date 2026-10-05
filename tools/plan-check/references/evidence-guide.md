# Evidence guide: where evidence lives in a plan package

An eval package (`eval/packages/*.md`) has these sections, in order: a header (source, capture date), `## Repo facts`, `## Issue`, `## Thread highlights`, `## Repro evidence`, `## Candidate plan`, and `## Candidate plan comment`. In live mode, the same evidence lives on GitHub and in the student's drafts: the issue page, its comment thread, the student's own posted repro comment on that issue, the repo's CONTRIBUTING.md and templates, and the drafts `plan.md` and `comment.md`. Grade only what the drafts contain and quote; files elsewhere in the working directory are not part of the package.

## Diagnosis and grounding

- Where it lives: the cause is in the Candidate plan's first part, whatever it is called (Cause, Diagnosis, Root cause, Summary, or the first sentence of the plan). The behavior the cause must explain is in `## Repro evidence`: the numbered Steps, each step's result, and the Expected and Actual lines. Control steps are the ones that change one thing (a flag, a setting, an input, colors on or off, a component removed) and record whether the bug stays. In live mode, the repro evidence is the student's posted repro comment on the issue, as quoted in `plan.md`.
- Where wrong causes come from: `## Thread highlights` and the issue body often carry a confident guess. A plan that copies one must still fit the repro steps.
- What good looks like: the cause explains the failing step, and every control step is consistent with it. Bad: a control step shows the bug with the blamed part absent or unchanged (calib-03: the plan blames key bindings, but step 3 is still slow with no pager, and step 2 is instant with the same bindings and colors off). Also bad: a fix that only catches or hides the error when the repro shows where it comes from.

## Scope

- Where it lives: the Candidate plan's Change, Changes, Approach, Scope, In/Out, Not in scope, and Files sections, and any change mentioned under Test or Risks. In live mode, the same sections of `plan.md`.
- What good looks like: one bounded change aimed at the bug, plus any other site the same cause reaches (calib-01: one callback in `sync_controller.go`; Out: how push status is computed and other views). Bad: the fix bundled with a refactor, rename, migration, dependency bump, new flag or feature, or "while I'm in there" cleanup; or an out-of-scope line that rules out what the repro points at.

## Executability

- Where it lives: the Candidate plan's Change or Approach section, and any named files, functions, modules, or callbacks. In live mode, the Files and Approach sections of `plan.md`.
- What good looks like: someone new could open the named file or function and start, because the plan says where and what (calib-01: "the push completion callback in `pkg/gui/controllers/sync_controller.go` adds the commits context to its post-push refresh scope"). Bad: "poke around the editor code this weekend", "investigate and decide", or a goal with no place and no action (calib-02).

## Test plan

- Where it lives: the Candidate plan's Test or Test plan section, plus any automated test described under Change or Changes. Compare it with `## Repro evidence` Steps and the Expected line. In live mode, the Test plan section of `plan.md` read against the student's posted repro steps.
- What good looks like: the repro steps re-run (by hand, or as a test that uses the repro's input), with the result that proves the fix named (calib-01: "at step 3 the color must flip without leaving the view"; or an expected exit code, output line, or timing). Bad: "run the full test suite" with no outcome for this bug (calib-04), "verify it works", or a smoke test that would pass with the bug still there.

## Honesty

- Where it lives: the Candidate plan's Risks, Unknowns, or Open questions section, any hedged sentence ("I think", "assuming", "not yet confirmed"), and the plan comment. In live mode, also `plan.md`'s `## Deviations` section, where a build that changed from the posted plan records what changed and why.
- What good looks like: anything the repro did not show (another OS, a second call site, a side effect) is labelled a guess or open question. Bad: a cause, a site, or an outcome stated as certain when no repro step showed it.

## Comms

- Where it lives: the Candidate plan comment, read against `## Thread highlights` and `## Repo facts`. In Thread highlights, each comment's author association is shown; OWNER, MEMBER, and COLLABORATOR comments are maintainer direction. In Repo facts, the `contribution policy` line gives the AI rules and says where they apply (issues and comments, "any form", or pull requests only). In live mode: the issue thread on GitHub (author badges such as Owner, Member, Collaborator) and the repo's CONTRIBUTING.md, read against `comment.md`.
- What good looks like: the comment follows, or openly answers, every maintainer direction (calib-01's comment keeps the change minimal because of the review-bandwidth note in CONTRIBUTING). If the policy requires AI disclosure in comments or "in any form", the comment names the tool and what it was used for. Bad: a comment proposing the approach a maintainer already ruled out, ignoring a "please discuss first" or "wait for X", or leaving out a disclosure the policy requires for comments.
