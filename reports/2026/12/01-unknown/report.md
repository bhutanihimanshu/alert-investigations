# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-01-2e1a42ae
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-01T13:33:15.707Z
**Status**: delivering

## Root Cause

**Summary**: Root cause remains unconfirmed. Model timeouts are a historical lead; Redis limiter failures remain an alternative. Current evidence establishes only a container-level ERROR spike, not what caused POST /conversations/grammar/check failures. Authenticated incident logs, absolute route counts and deployed revision are required to distinguish these hypotheses.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: conversations-api ERROR logs peaked at 80/min versus a preceding median of 19/min and maximum of 53/min. These are container-wide counts; attribution to POST /conversations/grammar/check is unverified. The alert reports 1.1811% 5xx against a 1% threshold, but absolute route error/request counts are unavailable. Historical grammar stream failures and 3-second timeouts are relevant leads, not confirmed current causes. Grafana authentication, log permissions and Kubernetes connectivity blocked corroboration.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct, but root cause is unconfirmed. The container-wide ERROR spike cannot distinguish model failures from Redis limiter failures.

Need authenticated production HyperDX logs for 18:56:15–19:06:15 IST on December 1: WARN `[GRAMMAR-CHECK] engine failed` and ERROR `[CONVERSATIONS-AI] grammar-check rate limit unavailable`, including durations and error fields. Also need absolute route request/5xx counts over the alert evaluation window, available traces, and deployed image/SHA to assess PR #39091 coverage.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Container-wide ERROR logs peaked at 80/min versus a baseline median of 19/min. No route-specific attribution or causal mechanism was established. | ✗ |
| Slack | Previous grammar failures were attributed to a 3-second model timeout. The current alert thread contains no diagnosis; historical context cannot confirm today's cause. | ✗ |
| Grafana | Authentication failed. The reported 1.1811% 5xx rate, absolute request/error counts and resource health remain independently unverified. | ✗ |
| Kubernetes | Connectivity prevented verification of pod health and deployed revisions. Empty event/deployment arrays represent unavailable evidence. | ✗ |
| Deep dive | Production logs were inaccessible. PR #39091 was open and unmerged, which does not establish production contents or distinguish model failures from Redis limiter failures. | ✗ |

### Discrepancies
- No two independent sources establish the causal chain for this incident; repeated summaries of the same histogram are not independent corroboration.
- Container-wide ERROR counts cannot explain the route-specific 5xx percentage without route request/error counts and matching timestamps.
- False values for identity skew and cross-container impact mean unassessed, not ruled out.
- Falsification remains incomplete: inspect current model-failure and Redis-limiter logs, verify the deployed dependency paths, and correlate each failure type with route 5xx timing.
- The actual alert evaluation window is unknown; the supplied log query and constructed URL use different windows, and neither returned verified incident entries.

## Deep Dive Findings

{
  "status": "blocked_partial_findings",
  "root_cause": null,
  "confidence": "low",
  "summary": "Production logs remain inaccessible. Model failures and Redis limiter failures cannot be distinguished from the supplied container-wide ERROR spike.",
  "window": {
    "ist": "2026-12-01 18:56:15–19:06:15",
    "utc": "2026-12-01T13:26:15Z/2026-12-01T13:36:15Z"
  },
  "new_findings": [
    {
      "finding": "PR #39091 is currently OPEN and unmerged.",
      "head_sha": "f1cc8f7c35e813f5a364a30f83b7885b92df198d",
      "url": "https://github.com/GoHighLevel/marketplace-backend/pull/39091",
      "limitation": "PR status does not establish deployed contents or production coverage."
    }
  ],
  "access_checks": [
    {
      "path": "Production HyperDX /api/me connectivity check",
      "result": "Connection timed out after approximately 8 seconds; no HTTP response."
    },
    {
      "path": "Existing saved authentication to hyperdx.clickhouse.cloud/api/sources",
      "result": "HTTP 401; no sources retrieved."
    },
    {
      "path": "Available native tools",
      "result": "No ClickStack, HyperDX or browser connector available."
    }
  ],
  "unverified": {
    "model_failure_durations_and_errors": null,
    "redis_limiter_errors": null,
    "absolute_route_requests": null,
    "absolute_route_5xx": null,
    "alert_evaluation_window": null,
    "incident_traces": null,
    "deployed_image": null,
    "deployed_sha": null
  },
  "log_queries_used": [],
  "log_query_status": "No incident log queries executed because source access failed.",
  "log_explorer_urls": [],
  "production_dashboard_url": "https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e",
  "next_action": "Restore production HyperDX connectivity and authentication, then query conversations-api for WARN '[GRAMMAR-CHECK] engine failed' and ERROR '[CONVERSATIONS-AI] grammar-check rate limit unavailable' in the stated window. Retrieve latencyMs, timedOut, error fields, traces and deployment revision; obtain absolute route request/5xx counts over the actual alert evaluation window.",
  "changes_made": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-api%22%0Aseverity%3E%3DERROR%0A%28jsonPayload.message%3A%22%2Fconversations%2Fgrammar%2Fcheck%22%20OR%20httpRequest.requestUrl%3A%22%2Fconversations%2Fgrammar%2Fcheck%22%29;timeRange=2026-12-01T13%3A26%3A15Z%2F2026-12-01T13%3A36%3A15Z?project=highlevel-backend)

### Related incidents
- [Previous grammar failures attributed to model timeout — 30 Nov](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796042166941049)
- [Grammar timeout and fallback fix awaiting QA — 1 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796110064174619)
- [Conversations deployment with successful production sanity — 1 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796059302081509)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 702.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 121.6s | ✗ grafana: expired |
| grafana-worker | worker | 32.1s | ✓ |
| kubectl-worker | worker | 94.4s | ✓ |
| log-explorer-worker | worker | 60.9s | ✓ |
| slack-worker | worker | 84.5s | ✓ |
| triage | worker | 15.1s | ✓ |
| triage_llm_ranking | decision | 29.8s | ✓ |
| deep_dive_pass_1 | worker | 82.5s | ✓ |
| follow_up_check | decision | 11.2s | ✓ |
| deep_dive_pass_2 | worker | 88.1s | ✓ |
| follow_up_check | decision | 12.7s | ✓ |
| deep_dive_pass_3 | worker | 50.7s | ✓ |
| cross_validation | worker | 19.3s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IZXAU7YG678F7|#141420 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 1.1811023622047243 dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-api|here> *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IZXAU7YG678F7|#141420 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.1811023622047243 dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T13:47:22.189Z*