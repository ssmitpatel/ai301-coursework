# Getting codex-lb's account-count metric to report real numbers

## Overview

codex-lb is an open-source Python service with about 3.4k GitHub stars that pools several ChatGPT accounts behind one proxy and spreads requests across them. It declared a Prometheus metric, `codex_lb_accounts_total`, to count accounts by status, but no code ever set it, so operators had nothing to alert on when the pool ran low. I added a small function that counts accounts per status from the snapshot `RoutingAvailabilityCache.refresh_from_db()` already loads, and sets one gauge value per status, with 0 for statuses that have no accounts. PR #2765 is open and mergeable, and the CodeRabbit, GitGuardian, and label checks pass. No maintainer has reviewed it yet, and the test workflows are waiting for a maintainer to approve runs from a first-time contributor. https://github.com/Soju06/codex-lb/pull/2765

## What happened

The owner had already confirmed the bug, said "A PR is welcome", and pointed to where the fix should go. It was also the kind of work I want more of: Python backend code in a real, active project, with a wrong behavior I could show.

On `main` (a65294a2), with an empty pool and again with five accounts in four statuses, the `/metrics` scrape showed only the `# HELP` and `# TYPE` lines for `codex_lb_accounts_total` and no numbers at all.

```
# main a65294a2, five accounts in four statuses
$ curl -s http://127.0.0.1:9091/metrics | grep codex_lb_accounts_total
# HELP codex_lb_accounts_total Total accounts by status
# TYPE codex_lb_accounts_total gauge
```

The function runs at startup and every time routing refreshes, and it came with an OpenSpec change and tests.

```python
def _publish_account_status_counts(snapshot: Mapping[str, AccountStatus]) -> None:
    if not PROMETHEUS_AVAILABLE or accounts_total is None:
        return
    counts = Counter(snapshot.values())
    for status in AccountStatus:
        accounts_total.labels(status=status.value).set(counts.get(status, 0))
```

My new test failed on `main` (`assert None == 2.0`) and passed with the fix (5 passed).

```
# app/modules/proxy/account_cache.py reset to main
E           AssertionError: assert None == 2.0
E            +  where None = get_sample_value('codex_lb_accounts_total', {'status': 'active'})
1 failed, 4 deselected in 1.70s

# with the fix
5 passed in 1.95s
```

The scrape on my branch then matched the database: 2 active, 1 rate_limited, 1 paused, 1 deactivated, and 0 for the rest.

```
# my branch, same five accounts
codex_lb_accounts_total{status="active"} 2.0
codex_lb_accounts_total{status="rate_limited"} 1.0
codex_lb_accounts_total{status="quota_exceeded"} 0.0
codex_lb_accounts_total{status="paused"} 1.0
codex_lb_accounts_total{status="reauth_required"} 0.0
codex_lb_accounts_total{status="deactivated"} 1.0
```

CodeRabbit's "Linked Issues" check failed because my PR said `Fixes #2426` while it only covered the counts half of the issue and left out the availability gauge. I switched it to `Refs #2426`, which is what codex-lb's CONTRIBUTING.md asks for partial work, so GitHub no longer marks the PR as closing the issue. I also said so in the description and replied in the thread.

```
- Linked issue: Fixes #2426
+ Linked issue: Refs #2426. This is partial cover: it fixes the `accounts_total{status}` half of the issue and leaves the availability gauge out, so the issue stays open for that part (see "Not in this PR" below).
```

## Limitations and what's next

It doesn't add the availability gauge the issue also asks for, and status changes the load balancer writes (like `rate_limited`) only show up in the count after the next routing refresh or a restart. Once the owner answers my scoping question, I'd build the availability gauge under `account_eligibility` and document it in `docs/`, the way their comment on the issue describes.
