# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-08-5f542c76
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-08T16:38:12.325Z
**Status**: delivering

## Root Cause

**Summary**: The grammar-check 5xx increase is established. Five-second deadline expiry is the leading hypothesis, supported by team observations and compatible inspected code. Provider slowdown as the trigger, deployed fallback behavior, and CPU contribution remain unconfirmed; no root cause meets the two-independent-source causal-validation requirement.
**Confidence**: low
**Category**: unconfirmed

## Triage

**Primary Anomaly**: error_spike
**Details**: POST /conversations/grammar/check on conversations-api recorded approximately 546 5xx responses among 34,419 requests over 15 minutes: 1.586%, versus a seven-day weighted baseline of 0.463%. Traffic was near historical p95; saturation is unproven. Same-day Slack context reports five-second model timeouts, consistent with earlier grammar timeout/stream-failure candidates, but incident logs were inaccessible. The historical Gmail defect affects a different route and does not match.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct: five-second deadline failures are the strongest hypothesis, but root cause is unconfirmed.

Need incident WARN/ERROR logs linked by request, minute and pod; Langfuse provider latency and fallback outcomes; pod CPU correlation; and corrected image digest-to-commit/config verification. Provider slowdown and Redis failures remain unconfirmed.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms elevated route failures: approximately 546/34,419 requests returned 5xx (1.586%), versus a 0.463% baseline. Does not identify timeout or provider attribution. | ✓ |
| Slack incident context | Team reports five-second grammar timeouts and slower OpenAI responses during the same evening. Provider traces were not independently retrieved. | ✓ |
| Source inspection | Inspected code maps timeouts to 504 and excludes them from fallback; both models share a five-second deadline. Incident image-to-commit mapping remains unresolved. | ✓ |
| Cloud Logging histogram | Container-wide ERROR counts peaked during the incident, but route-specific logs were inaccessible. This does not independently corroborate grammar timeouts. | ✗ |
| Kubernetes and registry | Registry digest was verified, but pod inspection was blocked and deployed source provenance remains unresolved. Neither confirms the failure mechanism. | ✗ |

### Discrepancies
- Agreement supports the endpoint anomaly and a plausible deadline mechanism, not an independently verified causal chain from provider slowdown to 5xx responses.
- Alert-reported 1.1709% differs from the measured 15-minute 1.586%; the alert evaluation window was not verified.
- Correct incident image_spec digest is c5fa349188688879ff89d0c83ad1a8e8b4d0e6a34eca47aa9439e1f3ae73ecd2; the earlier 1a660c9a reference came from a separate image label.
- Slack reports no throttling, while metrics show some pods with throttled-period ratios near 61%. Error-to-pod correlation is unavailable, so CPU causation remains unproven.
- Falsification remains incomplete: predominantly non-timeout failures or normal provider durations on failing requests would weaken the deadline/provider hypothesis. Required incident WARN logs and traces were unavailable.

## Deep Dive Findings

{
  "status": "partial",
  "summary": "Registry digest verified. Source inspection explains why fallback does not rescue timeouts. Incident logs and provider traces remain unavailable; root cause is unconfirmed.",
  "window_ist": {
    "start": "2026-12-08T21:53:10+05:30",
    "end": "2026-12-08T22:08:10+05:30"
  },
  "findings": [
    {
      "topic": "Corrected registry provenance",
      "evidence": "Fresh incident-time kube_pod_container_info identifies all 304 containers with image_spec gcr.io/highlevel-backend/marketplace-conversations@sha256:c5fa349188688879ff89d0c83ad1a8e8b4d0e6a34eca47aa9439e1f3ae73ecd2. GCR describe independently confirms this digest.",
      "correction": "The previously queried 1a660c9a... digest comes from the separate image label, not image_spec.",
      "commit_mapping": "Unresolved. Registry tags are green and latest; neither establishes the incident commit. The returned epoch timestamp is not useful build evidence."
    },
    {
      "topic": "Fallback behavior",
      "evidence": "At inspected commit 762fedac1a6b6546a4e94259b92efeef2c383b57, fallback runs only for provider status 429 or >=500. Timeout errors bypass fallback. Both models share one 5000ms deadline.",
      "implication": "Adding a backup model does not protect against a primary model consuming the full deadline.",
      "limitation": "Source behavior verified, but this commit is not yet linked to the incident image.",
      "source_url": "https://github.com/GoHighLevel/marketplace-backend/blob/762fedac1a6b6546a4e94259b92efeef2c383b57/apps/conversations/src/grammar/llm.engine.ts"
    },
    {
      "topic": "Failure classification",
      "evidence": "The inspected service logs engine failures at WARN with latencyMs, timedOut, errorName and errorStatus. Classified timeouts become 504; other engine failures become 503. Rate limiting executes before the model call.",
      "implication": "ERROR-only searches cannot distinguish these mechanisms. Deadline classification alone does not establish provider slowdown.",
      "source_url": "https://github.com/GoHighLevel/marketplace-backend/blob/762fedac1a6b6546a4e94259b92efeef2c383b57/apps/conversations/src/grammar/grammar.service.ts"
    },
    {
      "topic": "CPU contribution",
      "evidence": "Fresh metrics confirm a 1.1-core CPU limit for all 304 containers. Saved incident metrics show peak per-pod CPU of 1.08 cores and maximum throttled-period ratios near 61%.",
      "correlation": "Unresolved. Grouping grammar 5xx metrics by pod returned 546 errors without a pod label, preventing direct error-to-pod correlation.",
      "limitation": "Throttled-period percentage is not percentage of execution time lost; these values do not prove CPU caused grammar failures."
    }
  ],
  "causal_assessment": {
    "leading_hypothesis": "Five-second deadline expiry",
    "root_cause": null,
    "provider_slowdown": "Unconfirmed",
    "redis_failures": "Unconfirmed",
    "cpu_contribution": "Unconfirmed"
  },
  "access": {
    "metrics": "Existing Grafana browser-session CLI; session validated.",
    "registry": "Existing gcloud authentication; read-only queries succeeded.",
    "logs": "HyperDX /api/sources returned 401. Automatic refresh failed because Chromium was sandbox-blocked. Outside-sandbox retry was rejected with 'approval request failed'.",
    "traces": "No native Langfuse connector available; no incident traces retrieved.",
    "delegation": "Subagent launch failed because its thread context could not be loaded."
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "source_urls": [
    "https://hyperdx.clickhouse.cloud",
    "https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796746990000&to=1796747890000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck&var-pod_name=All"
  ],
  "required_next_evidence": [
    "ClickStack WARN/ERROR outcomes linked by request, minute and pod, separating deadline failures, fallback attempts and limiter failures.",
    "Sampled Langfuse generation durations and terminal outcomes for matching requests.",
    "Immutable build provenance linking registry digest c5fa3491... to source commit."
  ]
}

## Evidence

### Dashboards (incident window)
- [5xx percentage — conversations-api grammar/check, elevated before 22:08 IST](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796744290000&to=1796747890000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck&var-pod_name=All&viewPanel=14)
- [Request rate by status — conversations-api grammar/check, modest traffic increase](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796744290000&to=1796747890000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck&var-pod_name=All&viewPanel=1)

### Related incidents
- [Earlier grammar alert: team reports OpenAI slowdown and five-second timeouts — 8 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796747144564949?thread_ts=1796740193.668619)
- [Grammar timeout and fallback change deployed with production sanity — 3 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796287998877399)
- [Grammar QA documents remaining deadline failures and fallback verification limits](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796110064174619)
- [Conversations service token-rotation deployment — 8 Dec](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1796726016952149)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 959.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.0s | ✓ |
| grafana-worker | worker | 140.8s | ✓ |
| kubectl-worker | worker | 79.0s | ✓ |
| log-explorer-worker | worker | 73.2s | ✓ |
| slack-worker | worker | 86.9s | ✓ |
| triage | worker | 17.7s | ✓ |
| triage_llm_ranking | decision | 43.4s | ✓ |
| deep_dive_pass_1 | worker | 208.1s | ✓ |
| follow_up_check | decision | 16.8s | ✓ |
| deep_dive_pass_2 | worker | 107.8s | ✓ |
| follow_up_check | decision | 14.9s | ✓ |
| deep_dive_pass_3 | worker | 139.3s | ✓ |
| cross_validation | worker | 28.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9859APSBPR87|#142628 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.1708586296617518 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9859APSBPR87|#142628 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.1708586296617518 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T16:51:19.385Z*