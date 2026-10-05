# Unit 3 — Plan and Build

Path: `beat-1-sandbox/unit-3/plan-and-implement.md`

Record of your plan, the branch you built it on, and the evaluation runs that produced
`eval-run.txt`. This file is graded at the path above; a copy kept anywhere else in the
repository is not read.

Complete every labelled field below. Each is graded on its own; content placed under the wrong
label is not graded.

---

## Posted upstream

**GitHub username**

ssmitpatel

**Plan comment**

https://github.com/codepath/pathreview-ai301-fa26-s1/issues/69#issuecomment-5987781172

`````markdown
Here's my plan for #69, built from my repro above (https://github.com/codepath/pathreview-ai301-fa26-s1/issues/69#issuecomment-5901551850).

**Diagnosis.** Both `json.loads` call sites in `parse_review_output` pass the parsed value straight to `_parse_json_output`, which calls `data.items()` at line 68. In my repro, a raw array crashed through line 48 (step A), and the same array inside a ```` ```json ```` fence crashed through line 41 (step B). A JSON object parsed fine (step C). So the crash depends on the top-level value not being a dict, and it happens at both call sites.

**Change.** On a branch `fix/69-json-array-fallback` in my fork:

1. `rag/generator/output_parser.py`: at both call sites, call `_parse_json_output(data)` only when `isinstance(data, dict)`. Anything else falls through to the existing `_parse_plaintext_output` fallback, which the issue asks for.
2. `tests/unit/test_output_parser.py`: remove the `xfail` marker from `test_json_array_fallback`, as the issue says, and add a fenced-array test, since the existing one only reaches line 48.

**Not changing:** array items as separate sections (new behavior, not the fallback), the `# noqa: F841` accumulator line, `_parse_json_output` itself, and the caller in `review_generator.py`.

**Test.** I'll write the tests first and confirm they fail with the `AttributeError`. Then, after the fix, I'll re-run my repro steps A–E. Expected: A and B return one `general_feedback` section with exit code 0 instead of the traceback, C is unchanged, and the array test passes both normally and with `--runxfail`.

**Open questions.** From reading the code, the only caller (`review_generator.py:76`) doesn't catch this error, so I don't expect anything depends on the crash, but I haven't run that path. The guard also covers JSON scalars like `42` or `null`. I expect those crash the same way today, but I haven't run them.

jacho15 and Mamadouba2004 have posted the same guard-at-both-sites approach above. This one is mine, from my own repro: the fenced-array test comes from step B, the fenced path I reported on Sep 30. I'll add a follow-up here if the build ends up different from this plan.

I used Claude Code as an assistant; I ran every command myself and understand each part of this plan.
`````

---

## Your branch

**Branch**

fix/69-json-array-fallback

**Evidence**

My Unit 2 repro steps A–E, run with the same commands from the repo root in Git Bash (Windows 11, Python 3.13.7, repo `.venv`). **Before** is the output I posted in my Unit 2 repro comment (https://github.com/codepath/pathreview-ai301-fa26-s1/issues/69#issuecomment-5901551850), on `main` at `f89c06f`. **After** is the same commands on `fix/69-json-array-fallback`.

**A. Raw JSON array**

```bash
.venv/Scripts/python - <<'EOF'; echo "exit code: $?"
import json
from rag.generator.output_parser import parse_review_output
raw = json.dumps(["First feedback item", "Second feedback item"])
print(parse_review_output(raw))
EOF
```

Before:

```text
Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "D:\codepath\ai301\pathreview-ai301-fa26-s1\rag\generator\output_parser.py", line 48, in parse_review_output
    return _parse_json_output(data)
  File "D:\codepath\ai301\pathreview-ai301-fa26-s1\rag\generator\output_parser.py", line 68, in _parse_json_output
    for key, value in data.items():
                      ^^^^^^^^^^
AttributeError: 'list' object has no attribute 'items'
exit code: 1
```

After:

```text
2026-10-04 23:52:20 [info     ] plaintext_output_parsed        content_length=47
[FeedbackSection(section_name='general_feedback', content='["First feedback item", "Second feedback item"]', confidence=0.7, suggestions=[])]
exit code: 0
```

**B. The same array inside a ```` ```json ```` fence**

````bash
.venv/Scripts/python - <<'EOF'; echo "exit code: $?"
import json
from rag.generator.output_parser import parse_review_output
raw = "```json\n" + json.dumps(["First feedback item", "Second feedback item"]) + "\n```"
print(parse_review_output(raw))
EOF
````

Before:

```text
Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "D:\codepath\ai301\pathreview-ai301-fa26-s1\rag\generator\output_parser.py", line 41, in parse_review_output
    return _parse_json_output(data)
  File "D:\codepath\ai301\pathreview-ai301-fa26-s1\rag\generator\output_parser.py", line 68, in _parse_json_output
    for key, value in data.items():
                      ^^^^^^^^^^
AttributeError: 'list' object has no attribute 'items'
exit code: 1
```

After:

````text
2026-10-04 23:52:21 [warning  ] raw_json_parsing_failed
2026-10-04 23:52:21 [info     ] plaintext_output_parsed        content_length=59
[FeedbackSection(section_name='general_feedback', content='```json\n["First feedback item", "Second feedback item"]\n```', confidence=0.7, suggestions=[])]
exit code: 0
````

**C. Control: a JSON object**

```bash
.venv/Scripts/python - <<'EOF'; echo "exit code: $?"
import json
from rag.generator.output_parser import parse_review_output
raw = json.dumps({"summary": "Looks good"})
print(parse_review_output(raw))
EOF
```

Before:

```text
2026-09-29 20:11:51 [info     ] json_output_parsed             section_count=1
[FeedbackSection(section_name='summary', content='Looks good', confidence=0.85, suggestions=[])]
exit code: 0
```

After (unchanged, as the plan expected):

```text
2026-10-04 23:52:21 [info     ] json_output_parsed             section_count=1
[FeedbackSection(section_name='summary', content='Looks good', confidence=0.85, suggestions=[])]
exit code: 0
```

**D. The covering test, normal run**

```bash
.venv/Scripts/python -m pytest "tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback" -v
```

Before:

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback XFAIL (issue #69 ...) [100%]
1 xfailed in 0.71s
```

After (xfail marker removed):

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback PASSED [100%]
============================== 1 passed in 0.22s ==============================
```

**E. The same test with `--runxfail`**

```bash
.venv/Scripts/python -m pytest "tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback" -v --runxfail
```

Before:

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback FAILED                [100%]
tests\unit\test_output_parser.py:149:
rag\generator\output_parser.py:48: in parse_review_output
    return _parse_json_output(data)
E       AttributeError: 'list' object has no attribute 'items'
rag\generator\output_parser.py:68: AttributeError
FAILED tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback - AttributeError: 'list' object has no attribute 'items'
1 failed in 0.34s
```

After:

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback PASSED [100%]
============================== 1 passed in 0.22s ==============================
```

**New fenced-array test (written before the fix, per the plan)**

```bash
.venv/Scripts/python -m pytest "tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback" "tests/unit/test_output_parser.py::TestOutputParser::test_json_array_in_code_fence_fallback" -v --tb=short
```

Before the guards (markers already removed, tests first):

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback FAILED [ 50%]
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_in_code_fence_fallback FAILED [100%]
rag\generator\output_parser.py:48: in parse_review_output
E   AttributeError: 'list' object has no attribute 'items'
rag\generator\output_parser.py:41: in parse_review_output
E   AttributeError: 'list' object has no attribute 'items'
============================== 2 failed in 0.42s ==============================
```

After the guards (whole file, then whole unit suite):

```text
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_fallback PASSED [ 45%]
tests/unit/test_output_parser.py::TestOutputParser::test_json_array_in_code_fence_fallback PASSED [ 50%]
============================= 20 passed in 0.24s ==============================

$ .venv/Scripts/python -m pytest tests/unit -q
377 passed, 52 xfailed, 2 warnings in 8.05s
```

## Eval iterations

Answer all four sections. Quote source text directly; paraphrase does not satisfy these
fields.

**Run history**

1. Run 1 (full, all 20 scored packages, `--save-run eval-run.txt`): **20/20**. Categories: clear-accept 7/7, scope-creep 4/4, thread-convention 2/2, unbuildable 3/3, wrong-cause 4/4. Bar: PASS.

That was my only run, and it's the one in `eval-run.txt` (`agreement: 20/20 scored items (bar: 18/20: PASS)`). I didn't do any `--only` re-grades because there were no disagreements to fix. The rubric, evidence guide, and procedure I uploaded are the same files that run graded; their sha256 fingerprints match the header of `eval-run.txt`.

**Package analysis**

**pkg-20** (ghostty-org/ghostty, category thread-convention). My rubric said **reject** and the gold label says **reject**.

The plan itself is strong, and my rubric passed it on the four plan checks. From the run's per-check output:
- cause-fits-repro: pass, "Stale `prev` after mid-print page growth explains steps 1-2 panics; control without hyperlink (no growth) passes, consistent"
- test-shows-fix: pass, "Both fuzz cases plus control re-run, must pass instead of panicking at the assert; would fail with bug present"

It was held only by **comment-follows-thread**: "Policy requires AI disclosure in any form (tool and extent); comment contains none". The repo facts say "All AI usage in any form must be disclosed, stating the tool used and the extent of the assistance", and the plan comment ("I reproduced both fuzz cases on current main ... pending the print benchmark.") never mentions AI.

My rubric read it that way because the check scopes disclosure by where the policy applies. A policy limited to pull requests wouldn't hold a plan comment, but "in any form" covers issue comments too. So a good plan still isn't ready to post here. This package is why the comms check has to exist: none of the four plan checks can see it.

**Check rationale**

From `tools/plan-check/rubric.md`:

> | comment-follows-thread | the plan comment, read against (a) the thread highlights' comments by maintainers (author association OWNER, MEMBER, or COLLABORATOR) and (b) the repo-facts contribution policy's AI-use rules | Fail if a maintainer in the thread asked for something specific (an approach, a place for the fix, "don't do X", "wait for Y", "discuss before a PR") and the plan or comment goes against it or ignores it without saying why. Fail if the policy requires disclosing AI use in issues, comments, or "in any form" and the comment does not name the tool and the extent of its use. A disclosure rule the policy limits to pull requests does not apply to the plan comment, and an "own words" rule is met by a specific first-person comment. No maintainer direction and no comment-level AI requirement: pass. | required |

Why it reads this way: our group's activity version was "passes if it doesn't ignore or contradict maintainer direction (OWNER, COLLABORATOR, MEMBER) and includes any AI disclosure the policy requires." Before my first run, I read the contribution-policy lines across the 20 packages, and that version was too loose in two places. First, "any AI disclosure the policy requires" doesn't say *where* the policy requires it. pkg-09's policy requires it only in the pull request ("must state the tool and the extent of its use in the pull request"), so that wording could wrongly hold a good plan comment there. I scoped it to issues, comments, and "in any form". Second, "maintainer direction" was vague, so I listed what counts (an approach, a place for the fix, don't, wait, discuss first), and I allowed going against it only with a stated reason. I also kept my Unit 2 reading of "own words" policies: a specific first-person comment meets it, because the skill can't tell who typed a comment.

**Trade-offs**

The check only treats OWNER, MEMBER, or COLLABORATOR comments as maintainer direction, so it gives up direction from people who effectively lead a project but show up with another badge. pkg-20 shows this. mitchellh, who created Ghostty, appears as CONTRIBUTOR, and my run said: "mitchellh is CONTRIBUTOR, so no binding maintainer direction". His direction (the package summarizes it as "recomputing `prev` only if the underlying page capacity changed during an operation", because recomputing at every use is "too expensive for this hot path") didn't count. pkg-20 still came out reject, but only because of the AI-disclosure rule. A plan that ignored his hot-path warning and did disclose AI would pass this check. I accept that miss to keep the rule mechanical: author association appears on every thread comment, while "who really runs this project" is a judgment two graders would make differently. Nothing changed elsewhere because of this choice, since I made it before my only run and never loosened the check afterwards, so no canary re-runs were needed.

---

Related paths: `plan.md` and `eval-run.txt` in this directory; your skill's files in
`tools/plan-check/`.
