I opened a fix in codex-lb, an open-source Python service with about 3.4k GitHub stars that pools ChatGPT accounts, for a monitoring metric that was meant to count accounts but always came back empty. I reproduced the bug, wrote the fix and a test that proves it, and showed the metric reporting real account counts in the pull request.

The pull request is open, and no maintainer has reviewed it yet.

The project's review bot caught that I had linked a partial fix as if it closed the whole issue, and that taught me to read a project's contributing rules as closely as its code.

https://github.com/Soju06/codex-lb/pull/2765
