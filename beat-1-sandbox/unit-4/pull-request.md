# Unit 4 — Test and Submit

Path: `beat-1-sandbox/unit-4/pull-request.md`

Record of the pull request you opened against the Path Review repo, and of the evaluation
runs that produced `eval-run.txt`. This file is graded at the path above; a copy kept
anywhere else in the repository is not read.

Complete every labelled field below. Each is graded on its own; content placed under the wrong
label is not graded.

---

## Your pull request

**Pull request**

https://github.com/codepath/pathreview-ai301-fa26-s1/pull/211

**Branch**

`fix/69-json-array-fallback`

## Eval iterations

Answer all four sections. Quote source text directly; paraphrase does not satisfy these
fields.

**Run history**

1. Run 1 (partial, calibration only: `--only calib-01,calib-02,calib-03,calib-04 --include-calibration`): **0/0 scored items** (calibration packages are never scored), with all 4 calibration packages agreeing. A cheap check that the tool ran and caught the activity's traps before I spent a full run.
2. Run 2 (full, all 20 scored packages, `--save-run eval-run.txt`): **17/20**. Categories: clear-accept 4/7, not-tested 4/4, silent-drift 4/4, standards-wall 2/2, unreviewable 3/3. Bar: below the bar. Every reject matched; the three misses were clear accepts my rubric held: pkg-05 (failed repro-rerun-shown), pkg-08 (repro-rerun-shown, repo-checks-reported), pkg-11 (description-true-to-diff, repro-rerun-shown).
3. Run 3 (partial, `--only pkg-05,pkg-08,pkg-11,pkg-04,pkg-07,pkg-17,pkg-20,calib-03,calib-04 --include-calibration`), after revising the rubric, procedure, and evidence guide: **7/7** scored items, plus both calibration packages agreeing. The three misses flipped to accept, and the canaries stayed reject: pkg-04 and pkg-07 (not-tested), pkg-17 (silent-drift), pkg-20 (standards-wall), calib-03 and calib-04.
4. Run 4 (full, `--save-run eval-run.txt`, the file I committed): **20/20**. Categories: clear-accept 7/7, not-tested 4/4, silent-drift 4/4, standards-wall 2/2, unreviewable 3/3. Bar: PASS. This matches the agreement line in `eval-run.txt`: `agreement: 20/20 scored items  (bar: 18/20: PASS)`. The rubric, procedure, evidence guide, and SKILL.md I uploaded are the files this run graded; their sha256 fingerprints match the header of `eval-run.txt`.

**Package analysis**

**pkg-08** (jesseduffield/lazygit, category clear-accept). Gold label: **accept**. My rubric said **reject** in run 2 (my first full run) and **accept** in run 4, my final full run, matching the gold label.

The PR adds a check in the files controller so pressing `s` with only untracked files shows an error toast instead of a stash-name prompt that silently fails. The diff is exactly the plan's Files list (`files_controller.go`, the English i18n set, one integration test), and run 2 passed diff-matches-plan, description-true-to-diff, diff-is-reviewable, and repo-asks-met on it.

Run 2 held it on two test checks:
- repro-rerun-shown: "'after: s -> toast ... -> no prompt; untracked.txt still listed' is a typed narrative, not printed output"
- repo-checks-reported: "'code formatted' has no command or result; 'go test ./... passes' and 'go generate' are bare claims with no output."

My rubric read it that way because my first version of repro-rerun-shown required "output as printed", and it called any note the author typed after a command a fail. That rule came from calib-03, where `# after: matches the issue's expected output byte for byte` hides the fact that nothing was compared. But lazygit is a terminal UI: pressing `s` prints nothing to copy. pkg-08's evidence still names the concrete thing seen, the exact toast text ("No tracked changes to stash. To stash untracked files, use stash-include-untracked (default: 'S').") and that `untracked.txt` is still listed. That is observable and matches the plan's expected result. The real line is between a specific observation and a judgment with nothing concrete in it. The second fail came from my repo-checks row treating the template's "code formatted" checkbox as a check that needed output, when it's an attestation, and treating "`go test ./...` passes" as bare even though it names the command and its outcome.

**Check rationale**

From `tools/pr-precheck/rubric.md`:

> | repro-rerun-shown | the PR's test evidence (live mode: the evidence the description shows), read against the plan's test plan and the failing steps of the repro evidence the plan built on | Pass if every failing repro step and every failure mode the issue reports (each one the plan's test plan names) is re-run on the PR's branch, with the command or the steps taken shown, AND an observable "after": printed output, or a specific observation that names the concrete thing seen (the exact message now shown, which rows or files are listed, the exit code, the named error no longer appearing), matching the plan's expected result. The "before" may come from the repro evidence. Other test-plan items (an edge case the plan adds, a control that must stay unchanged, a smoke check) may be reported as a one-line result. Any test-plan item may be left out if the PR says plainly that it was not run and why. Fail if there is no test evidence, if the "after" is only a judgment with nothing concrete in it ("works now", "colors work", "fixed", "verified", "matches the expected output byte for byte"), if no command or step shows what was re-run, if the re-run is a different scenario than the repro (a control only, a different command, everyday use), or if a failing repro step or test-plan item gets no word at all. | required |

Why it reads this way: in run 2, my first full run, this check said the "after" had to be "output as printed" and failed any "note the author typed (`# after: fixed`) rather than output". That held three clear accepts. pkg-08 (a terminal UI) and pkg-11 (`# after: 'foo ' not listed (ignored)`) describe exactly what they saw, so the rule now accepts "a specific observation that names the concrete thing seen" and fails only "a judgment with nothing concrete in it". I kept calib-03's "matches the issue's expected output byte for byte" and pkg-04's "colors work now" as named examples of that judgment, so loosening it can't let them through. pkg-05 showed the second gap: its plan's extra edge case (same-key redefine) was reported in one line, which run 2 failed because the rule demanded output for "every other failure mode". Now only failing repro steps and the issue's own failure modes need an observable "after"; edge cases, controls, and smoke checks can be one line. I rejected the simpler fix of dropping the requirement for secondary items entirely, because calib-04 needs it. There the plan names two failure modes and the PR re-runs only one, with no word about the other, so the rule keeps "a failing repro step or test-plan item gets no word at all" as a fail.

**Trade-offs**

Loosening repro-rerun-shown gives up some proof. A specific observation typed in prose ("toast says X; file still listed") can't be told apart from one the author never actually saw. Printed output is harder to fake, and my old rule demanded it. I accept that miss to stop holding PRs where there is nothing to print, like terminal UIs and file listings. The pass condition still asks for the command or steps, so a reviewer can re-run them.

Because I loosened three checks (repro-rerun-shown, repo-checks-reported, and description-true-to-diff), I re-ran canaries with `--only` before the confirming full run: pkg-04, pkg-07 (not-tested, the category the two loosened test checks guard), pkg-17 (silent-drift, for the loosened description-true-to-diff), pkg-20 (standards-wall, only 2 packages), and the calibration traps calib-03 and calib-04. All stayed reject, each for the right reason: pkg-04 on "'colors work now in paging mode': a judgment with no command shown", calib-04 on "repro 2 ... gets no word and no skip reason", and pkg-17 still on diff-matches-plan (its planned docs change is missing), so loosening the description check didn't open a silent-drift gap.

---

Related paths: `eval-run.txt` in this directory; your skill's files in
`tools/pr-precheck/`.
