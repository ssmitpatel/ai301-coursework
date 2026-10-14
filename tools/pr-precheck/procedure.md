# Procedure: how this tool grades a PR package

These are steps for grading a pull request someone else wrote, not for writing one. Follow them in order. Where each part lives, in a bundle and in live mode, is in `references/evidence-guide.md`.

## Read order

1. Read the Issue (title and body). Write down in one line what goes wrong and under what trigger. If the issue lists more than one failure mode, number them.
2. Read the Plan context, before anything from the PR. From the plan, write down four lists:
   - (a) Changes: every change the plan commits to, with the file, function, or place it names.
   - (b) Out of scope: everything the plan says it will not touch.
   - (c) Test plan: each item, marked "repro" (it re-runs a failing step from the repro evidence, or a failure mode the issue reports) or "other" (an edge case the plan adds, a control that must stay unchanged, a smoke check, or a test-suite run).
   - (d) Deviations: every deviation note (live mode: `plan.md`'s `## Deviations`).
   From the repro evidence, write down each failing step and its "before" result.
3. Read the Repo facts (live mode: the PR template, `docs/CONTRIBUTING.md`, and `scope.md`'s house rules). List every ask a PR must meet: template sections, checklist items, the issue-reference form, required entries (changelog, whatsnew, docs), naming rules, the checks or suite the repo names, and the AI policy and whether it covers pull requests.
4. Read the Thread highlights. List every comment by an OWNER, MEMBER, or COLLABORATOR, and the direction it gives, if any.
5. Read the Candidate PR's Diff, before its title and description. List every changed file, and under each file, one line per hunk saying what it changes.
6. Read the Commits.
7. Only now read the Title and Description, then the Test evidence.

Why this order: the plan and the diff are the two things that decide fidelity, so both are written down before the description can tell you what to see. In the calib-03 activity package, a confident description ("no changes beyond the plan") hid a second file, `print/property.js`, that only shows up when the diff is read against the plan's file list.

## Evidence gathering

Gather one note per check. Use only the package text (in live mode: `plan.md`, `git diff main...HEAD`, `pr_draft.md`, `test_evidence.md`, the issue thread, and the repo's template and contributing guide).

1. diff-matches-plan: put the diff's file and hunk list (Read order 5) next to the plan's Changes list (2a). Mark each hunk "planned" (name the plan line), "counted as named" (a test for the bug, a required entry, or a line the planned change needs in the same file), "deviation noted" (quote the note), or "not in plan". Then mark each item of 2a "in diff" (name the hunk) or "missing", and for each missing item quote any note that explains it. Check each "not in plan" hunk against the Out of scope list (2b).
2. description-true-to-diff: copy every statement in the title and description about what the PR changes or contains. Next to each, write "true" (name the hunk that shows it), "false" (name what the diff shows instead), or "not shown" (the diff has nothing for it). Skip statements about test results here.
3. repro-rerun-shown: for each "repro" item in the test plan (2c), and for the issue's reported failure, find its re-run in the test evidence. Write down: the command or steps shown (or "none shown"); the "after" (copy it); whether that "after" is printed output, a specific observation (name the concrete thing it reports: the exact message, the rows or files listed, the exit code, the error gone), or only a judgment with nothing concrete ("works", "fixed", "matches"); whether the scenario is the repro's own (same input and trigger) or a different one; and whether it matches the plan's expected result. For each "repro" item with no re-run, quote any sentence that says it was skipped and why, or write "no word about it". For each "other" item, copy its one-line result, or write "no word about it".
4. repo-checks-reported: list each check or suite the repo names (Read order 3) and each suite run the plan's test plan names (2c). Next to each, copy the command and outcome the PR reports, or write "not mentioned". A bare "tests pass" with no command or suite named counts as "not mentioned" for every item. If a check's pasted output shows a failure, copy that line. Checklist items that attest to something other than running a check (formatting, docs) go to repo-asks-met.
5. diff-is-reviewable: go through every hunk again. For each, write "part of the change" or the debris kind (debug output, commented-out code, dead code, formatting churn, unrelated reorder or rename, drive-by edit, dependency or lockfile change, stray file) and copy the line. Use the commit list to find hunks a separate commit added ("bump", "gofmt", "cleanup", "wip").
6. repo-asks-met: for each ask from Read order 3, write where the PR meets it (quote the section, the `Closes #N` line, the diff entry, the disclosure line), "n/a with reason" (quote it), or "ignored". For a template, compare the description's sections one by one with the template's sections.
7. thread-direction-followed: put each maintainer direction from Read order 4 next to the diff and description, and write "follows", "goes against", or "answered with a reason".
8. title-names-the-change: copy the title.

## Check execution

1. Grade the checks in the rubric's table order, one at a time, using only the notes from Evidence gathering. Go back to the package only to copy a quote a note is missing.
2. Apply the pass condition exactly as the rubric states it. Grade pass if the condition is met and fail if the notes show it is not.
3. Grade unclear only when the package itself is missing the part the check reads: no diff for diff-matches-plan or diff-is-reviewable, no plan context for diff-matches-plan or repro-rerun-shown, no repo facts for repo-asks-met. An empty part of the PR is a fail, not unclear: "(none provided)" under Test evidence fails repro-rerun-shown, and a missing template section fails repo-asks-met.
4. A disclosed shortfall is graded as disclosed. If the description or a deviation note says plainly what was left out or changed and why, that item passes the check it belongs to. A shortfall you only find by comparing the diff, evidence, or template to the plan or repo is silent, and it fails.
5. Judge what the PR does and shows, not how it reads. A terse description that is true and a short evidence block with real output pass; a long, confident description earns nothing for sounding sure.
6. A hunk that is both outside the plan and debris fails both diff-matches-plan and diff-is-reviewable. Grade every check on its own evidence, and grade all of them even after one fails.
7. For each check, write one line: the check name, the grade, and the quote, file, or hunk that decided it.

## Verdict assembly

1. Collect the grades of the required checks: diff-matches-plan, description-true-to-diff, repro-rerun-shown, repo-checks-reported, diff-is-reviewable, repo-asks-met.
2. If every required check is pass, the verdict is accept. If any required check is fail or unclear, the verdict is reject.
3. Report the preferred checks (thread-direction-followed, title-names-the-change) with their grade and quote, but do not let them change the verdict.
4. Under the per-check lines, write the verdict. On a reject, repeat the line of the first required check that failed or was unclear, in table order, with its quote, so the author knows what to fix first.
5. In live mode, after the verdict, list any procedure gaps, then any voice-guide rule the title or description breaks, quoting the rule and the sentence. Neither changes the verdict.
6. End with the JSON block that SKILL.md describes: one entry per check in table order, grades mapped to "pass", "fail", or "unclear", and one evidence line each. Nothing comes after it.
