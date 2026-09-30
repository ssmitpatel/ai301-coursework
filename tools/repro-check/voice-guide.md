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

Every comment says in one line how I used AI, even where the repo doesn't require it, and makes clear the commands and output are mine.

- Wrong: "I traced the parser path and found exactly where the list breaks."
- Right: "I used Claude Code to help read the parser and organize this comment; every command and output below is from my own machine."

## Things I never post

- A fix date, "soon", or "PR incoming" before my repro is up.
- "Same as above", "+1", or "can confirm" without my own environment and output.
- A result I didn't run myself: a version, a run count, or a root cause I only read about.
- Output copied from a classmate's comment.
- An AI-written paragraph I haven't read and rewritten in my own words.