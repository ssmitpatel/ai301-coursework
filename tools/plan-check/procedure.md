# Procedure: how this skill grades a plan package

These are steps for grading a plan someone else wrote, not for writing one. Follow them in order. Where to find each part is in `references/evidence-guide.md`.

## Read order

1. Read the Issue (title, body, environment). Write down in one line what the user sees go wrong and under what trigger.
2. Read the Repro evidence. For each numbered step, write down: what was run or done, what changed from the step before (a flag, a setting, an input, a component turned on or off), and the result. Mark every control step: a step that changes one thing and shows whether the bug stays or goes. Then write, in one line, what the steps together point at as the cause. Do this before reading the plan.
3. Read the Thread highlights. List every comment whose author is OWNER, MEMBER, or COLLABORATOR, and write down any direction it gives (an approach, a place for the fix, something not to do, something to wait for). Comments by NONE or CONTRIBUTOR are context, not direction.
4. Read the Repo facts. Write down the contribution policy's AI rules and where they apply (issues and comments, "any form", or pull requests only).
5. Only now read the Candidate plan, then the Candidate plan comment.

Why this order: you form your own view of the cause from the evidence before a confident plan can steer you. In the calib-03 activity package, reading the plan first made a key-binding cause look right, even though repro step 3 showed the slowdown with no pager at all.

## Evidence gathering

Gather one note per check, using only the package text (in live mode, the drafts plus the issue thread and the student's posted repro comment).

1. cause-fits-repro: copy the plan's stated cause word for word. Under it, list every repro step from Read order step 2 and write "fits" or "contradicts" next to each, with the reason. Write down what the plan's change does to the cause: does it fix it, or only catch, hide, or retry around the error?
2. scope-bounded: list every change the plan says it will make, from every section (Changes, Approach, Scope, Files, Test). Next to each, write "needed for this bug" or "extra" and the reason. Copy any not-in-scope line, and compare it with what Read order step 2 says the repro points at.
3. stranger-can-start: for each change, write the place it names (file, function, module, callback) and what it does there. If a change has no place or no concrete action, copy its exact words.
4. test-shows-fix: copy the test steps and the expected result from the Test plan and from any test described under Changes. Write down which repro steps the test re-runs and what observable result it names. Then ask: would this test still pass if the bug were not fixed? Write yes or no and why.
5. comment-follows-thread: put the maintainer directions from Read order step 3 next to the plan and comment, and write "follows", "goes against", or "doesn't mention" for each. Put the AI rule from Read order step 4 next to the comment, and write whether the comment names the tool and how it was used, only if the rule covers comments.
6. unknowns-labelled: copy any sentence in the plan or comment that states, as fact, something no repro step showed.

## Check execution

1. Grade the checks in the rubric's table order, one at a time, using only the notes from Evidence gathering. Go back to the package only to copy a quote the note is missing.
2. Apply the pass condition exactly as the rubric states it. Grade pass if the condition is met and fail if the notes show it is not.
3. Grade unclear only when the part of the package the check needs is missing: for example, no repro evidence for cause-fits-repro, no test plan anywhere for test-shows-fix, or no plan comment for comment-follows-thread. Do not grade unclear because a check is hard to decide. Decide it from the notes, then write down why.
4. Judge what the plan says it will do, not its headings, length, or tone. A short plan with Cause, Change, and Test lines is graded the same as a long one. A confident or polished plan gets no credit for sounding sure.
5. A plan's test or scope can live under any heading. If the Test plan section is thin but the Changes section describes a test, grade the test from Changes.
6. Each check is graded on its own evidence. A fail on one check does not change the grade of another; grade every check even after one fails.
7. For each check, write one line: the check name, the grade, and the quote or repro step number that decided it.

## Verdict assembly

1. Collect the grades of the required checks: cause-fits-repro, scope-bounded, stranger-can-start, test-shows-fix, comment-follows-thread.
2. If every required check is pass, the verdict is accept. If any required check is fail or unclear, the verdict is reject.
3. Report unknowns-labelled (preferred) with its grade and quote, but do not let it change the verdict.
4. Under the per-check lines, write the verdict and repeat the line of the first required check that failed (in table order), with its quote or step number, so the author knows what to fix first.
5. In live mode, after the verdict, list any voice-guide rule the plan comment breaks, quoting the rule. This never changes the verdict.
6. End with the JSON block that SKILL.md describes, mapping pass, fail, and unclear to "pass", "fail", and "unclear", with one evidence line per check. Nothing comes after it.
