# Voice guide: how I talk upstream

## Who I am in threads

I'm an AI301 student. I've built LLM and agent apps, including one that parses coding agents' build and test output, but I'm new to this codebase and to working inside a pytest suite. On #69 I reproduce first and fix second, and readers can expect exact commands and real output from me, not guesses.

## Rules I write by

### Rule: Promise the investigation, not the fix

Before my repro is posted, I only promise what I will check and that I will report back. No fix, no PR, no date.

- Wrong: "I'll have a fix for the JSON array crash up by this weekend."
- Right: "I'll reproduce the JSON array crash on my machine and post my environment, commands, and output here."

### Rule: Run it before I say it

Anything I state as fact has output behind it that I produced. What I got from reading code is labeled as an expectation until I've run it.

- Wrong: "This is caused by `_parse_json_output` calling `.items()` on a list."
- Right: "From reading `output_parser.py`, I expect a top-level array reaches `_parse_json_output` and fails at `.items()`. I'll confirm that by running it."

### Rule: Credit the work already here, then say what's mine

When others have claimed or reproduced the issue, I name their work in one line, then say what my attempt adds. I never lean on their output as mine.

- Wrong: "Same as jacho15's report above, I can confirm this happens."
- Right: "jacho15 and wazimmerman have already posted reproductions. I'm reproducing independently on my own Windows setup and will post my own environment and output, noting where it differs from theirs."

### Rule: Say when AI helped

Every comment says in one short line that I used AI as an assistant, even where the repo doesn't require it, and that I ran and checked the work myself. One line is enough: AI is a tool I used, not the headline. The line must still be true, so I never claim I did something alone when AI drafted part of it.

- Wrong (hides it): "I traced the parser path and found exactly where the list breaks."
- Wrong (overdoes it): "I used Claude Code to help me read the parser, pick the fenced-input case, and organize this report; I ran every command above and copied every output from my own terminal."
- Right: "I used Claude Code as an assistant; I re-ran every command myself and understand each part of this plan."

### Rule: State the plan as a plan, and mark what I haven't run

A plan comment commits me to an approach, not to a result. I say what I will change and how I'll check it, tie the approach to my posted repro, and call anything my repro didn't show an open question.

- Wrong: "This fixes the parser for every malformed LLM response, PR coming shortly."
- Right: "My plan is a type check before both `.items()` calls in `parse_review_output`, then re-running my repro steps A–D. I haven't checked whether other callers rely on the crash; I'll note it if they do."

### Rule: The PR says exactly what the diff does (added for PRs)

The title names the behavior that changes, in plain words. The description lists what the diff changes, file by file, and nothing it doesn't. If the PR leaves something out or goes past the plan, I say so once, plainly, with the reason, and don't apologize for it.

- Wrong (title): "Fix #69"
- Right (title): "fix(rag): fall back to plaintext when parsed JSON is not an object"
- Wrong: "Implements the plan and also tidies up the parser a bit."
- Right: "Adds an `isinstance(data, dict)` guard at both `_parse_json_output` call sites. I left item-per-section handling for arrays out on purpose; the issue asks only for the fallback."

### Rule: Paste the output, don't describe it (added for PRs)

Every test claim in a PR has the command and its printed output under it, or the runner's summary line. A check that failed or didn't run is reported as it is, with the reason.

- Wrong: "All tests pass and the repro is fixed."
- Right: "`make test-unit`: `377 passed, 52 xfailed`. Repro A after the fix prints `FeedbackSection(section_name='general_feedback', ...)` and `exit code: 0`."

## Things I never post

- A fix date, "soon", or "PR incoming", before my repro or in my plan comment.
- "Same as above", "+1", or "can confirm" without my own environment and output.
- A result I didn't run myself: a version, a run count, or a root cause I only read about.
- Output copied from a classmate's comment.
- An AI-written paragraph I haven't read and rewritten in my own words.
- A ticked checkbox for something I didn't run, or a CI box ticked before CI has run.
- "Tests pass", "works", or "matches" with no output under it.
- "Implements the plan exactly" unless I've read `git diff main...HEAD --stat` against the plan's file list.