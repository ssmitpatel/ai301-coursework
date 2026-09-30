# Evidence guide: where proof lives in a reproduction package

## Environment

- Where it lives: eval bundle: the repro report's environment line or Environment section, compared with the `Environment:` line in the issue body and the repo-facts "bug reports" template asks. Live: the environment block in my repro draft, compared with the issue body on GitHub and the repo's README / CONTRIBUTING setup docs.
- What good looks like: the version of the software under test and the OS or platform are named, and every difference from the issue's environment (version, OS, driver, build profile, install method) is stated or plainly irrelevant to the bug. A platform-specific bug run on another platform without saying so fails.

## Steps

- Where it lives: the repro report's numbered steps, fenced command blocks, and inputs shown inline (`cat input.file`, config snippets, code snippets). Live: the same in my repro draft, plus the repo's own setup docs for the starting state.
- What good looks like: a stranger with the named version installed could make the same attempt: commands and UI actions are exact, and the input is shown, pointed to exactly in the issue ("ran the issue's script verbatim"), or described with every detail the trigger depends on. Hidden or vague steps fail ("set up the project", "a large file", "my usual config", a private repo nobody else can see).

## Behavior shown

- Where it lives: output excerpts, logs, exit codes, tracebacks, and screenshot descriptions in the repro report, compared with the error message, panic text, exit code, or symptom quoted in the issue body and in the thread highlights (including any maintainer note about what triggers it).
- What good looks like: the artifact shows the issue's exact failure (same message, panic, exit code, or symptom), produced by the same trigger the issue names (same input shape, flag, or action). A different error, a graceful validation message where the issue reports a crash, or a log that "looks right" but came from a different trigger is an adjacent failure, not this bug. A control run (the same command without the trigger, behaving correctly) strengthens it but is not required.

## Honesty

- Where it lives: every sentence that states a result, in the claim comment ("reproduced", "confirmed", "I understand the cause") and in the report's conclusion ("reproduced on 10 runs", "also on version X", "could not reproduce"), each paired with the output block that should back it.
- What good looks like: each stated result points to output shown in the report, and nothing is claimed beyond it (extra runs, other versions, a root cause). An honest cannot-reproduce shows the real attempt's output and says what differed from the issue's setup. Confident narration over a mismatched artifact is the failure this family exists to catch.

## Comms

- Where it lives: the claim comment, read against the issue title and body; the repo-facts contribution policy (AI section) and bug-report template, read against both comments. Live: the issue thread on GitHub and the repo's CONTRIBUTING.md, any AI_POLICY file, and its issue/PR templates.
- What good looks like: the claim names something only this issue has (the error, the input, the version) and says what I will investigate next, without guaranteeing a fix or a date. Where the repo requires AI disclosure in issues or comments (or "in any form"), a comment names the tool and how it was used. Where the repo requires human-written comments, the comments are specific first-person writing about this attempt, not boilerplate. A policy that asks for disclosure only in pull requests does not bind issue comments. Course eval packages count as AI-assisted work.