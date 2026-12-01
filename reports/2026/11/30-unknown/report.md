# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-01-d8e8f624
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-11-30T12:08:15.456Z
**Status**: delivering

## Root Cause

**Summary**: Unconfirmed. A 3-second model timeout is a plausible contributor supported by Slack attribution and compatible local source. Missing incident logs, route metrics and deployed-source mapping prevent distinguishing timeouts from stream or limiter failures.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: error_spike
**Details**: Alert reports 8.78% 5xx on POST /conversations/grammar/check in conversations-api; absolute errors, request volume and baseline remain unverified. Current Slack discussion attributes failures to a 3-second OpenAI timeout. Candidate inv-2026-11-19-09f85318 matches the grammar failure family but primarily involved stream failures, so timeout-only recurrence is unconfirmed. Current healthy pods do not establish alert-time health; recorded restarts occurred after detection.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct, but timeout-only attribution is unconfirmed.

Need incident-window 503/504 counts, request volume, latency and baseline; engine WARNINGs (`timedOut`, `errorName`, `latencyMs`) versus limiter ERRORs; and deployed image-to-source/config mapping to distinguish model timeouts, stream failures and Redis failures.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Responder attributes grammar failures to the 3-second OpenAI timeout; incident logs and metrics do not independently confirm this attribution. | ✓ |
| Source code | Local source supports a 3000 ms model deadline, but also stream-failure and Redis-limiter paths producing 5xx. Deployed image-to-source mapping is unverified. | ✓ |
| Historical investigation | Human-confirmed November 19 incident primarily involved stream failures, with fewer timeouts; it supports the failure family, not timeout-only recurrence. | ✗ |
| Grafana and logs | Access failures prevented verification of absolute errors, request volume, latency, baseline and incident-time error classification. | ✗ |
| Kubernetes | Recorded restarts occurred after detection. Current healthy pods neither establish incident-time health nor corroborate the timeout mechanism. | ✗ |

### Discrepancies
- No two independent incident-time sources establish the causal chain from model timeout to the reported 8.78% 5xx.
- Slack reports roughly 7% peak failures versus the alert's 8.78%; matching measurement windows are unavailable.
- The empty log histogram used CRM-conversations rather than conversations-api and cannot establish absence of errors.
- Stream failures and Redis-limiter failures remain unexcluded. Falsification requires incident-time 503/504 counts and engine WARNING versus limiter ERROR correlation; timedOut alone does not prove deadline expiry.
- Deployment preceded detection by approximately 2h47m–2h53m, but no evidence links its changes to this alert.

## Deep Dive Findings

{
  "status": "partial_access_blocked",
  "confidence": "low",
  "summary": "Timeout-only attribution remains unconfirmed. Incident logs and route metrics are inaccessible; source and historical evidence also support stream failures as an alternative.",
  "incident": {
    "app": "conversations-api",
    "route": "POST /conversations/grammar/check",
    "time_ist": "2026-11-30T17:38:15.456+05:30",
    "reported_5xx_percent": 8.784530386740332,
    "verified_503_count": null,
    "verified_504_count": null,
    "request_count": null,
    "latency": null,
    "baseline": null
  },
  "findings": [
    {
      "finding": "Source sets a 3000 ms deadline around the streamed model operation. Recognized timeout errors map to 504; other engine failures map to 503.",
      "limitation": "This verifies local source, not deployed configuration.",
      "source": "https://github.com/GoHighLevel/marketplace-backend/blob/5c038e5c0e7395b11222bcf019246b16391c286c/apps/conversations/src/grammar/llm.engine.ts"
    },
    {
      "finding": "timedOut is inferred from TimeoutError, AbortError, or a TimeoutError cause. It is not an independent measurement that the 3000 ms deadline expired.",
      "implication": "Correlate engine WARNING fields timedOut, latencyMs, errorName and errorStatus before attributing failures exclusively to provider latency.",
      "source": "https://github.com/GoHighLevel/marketplace-backend/blob/5c038e5c0e7395b11222bcf019246b16391c286c/apps/conversations/src/common/ai/ai.errors.ts"
    },
    {
      "finding": "Redis-backed rate limiting runs before the model call. Limiter failures produce a separate ERROR and 503; their contribution remains unmeasured.",
      "source": "https://github.com/GoHighLevel/marketplace-backend/blob/5c038e5c0e7395b11222bcf019246b16391c286c/apps/conversations/src/common/ai/ai-rate-limiter.ts"
    },
    {
      "finding": "SQLite independently confirms inv-2026-11-19-09f85318 is human-confirmed and primarily involved stream failures, with fewer three-second timeouts.",
      "implication": "Historical recurrence supports the grammar failure family, not timeout-only causation."
    }
  ],
  "deployment": {
    "verified_replicaset": "conversations-api-7f4c77d9fd",
    "verified_image": "gcr.io/highlevel-backend/marketplace-conversations@sha256:554c01a424171cb62d51753f8db53cae40d60e048d31b9603c98c4a96a30ceab",
    "image_to_source_mapping": null,
    "deployed_timeout_ms": null,
    "lookup_result": "Artifact Registry build-details request returned no output before cancellation."
  },
  "access": {
    "path": "Existing authenticated service scripts, read-only kubectl and SQLite.",
    "grafana": "Session validation returned HTTP 401.",
    "hyperdx": "Saved-session validation returned HTTP 401.",
    "native_connectors": "No ClickStack, Grafana or browser connector available.",
    "cloud_logging": "Not retried; current GCP skill documents production-log migration to ClickStack."
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "next_action": "Restore ClickStack and Grafana access; measure route-level 503/504 counts, total requests and baseline latency, classify engine WARNINGs versus limiter ERRORs, and resolve the image's build commit before assigning root cause.",
  "production_changes": false,
  "messages_posted": false
}

## Evidence

### Related incidents
- [Owner reports OpenAI timeout and existing fix ticket — 30 Nov](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796042166941049)
- [Previous grammar-check alert also reported latency above 3 seconds — 24 Nov](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1795531014415999)
- [Conversations deployment promoted before alert — 30 Nov](https://gohighlevel.slack.com/archives/C096N87SBFW/p1796030482436339)
- [Team describes recently released grammar feature and Statsig gating — 30 Nov](https://gohighlevel.slack.com/archives/C096N87SBFW/p1796029825822959)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 952.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 121.5s | ✗ grafana: expired |
| grafana-worker | worker | 35.6s | ✓ |
| kubectl-worker | worker | 127.1s | ✓ |
| log-explorer-worker | worker | 77.8s | ✓ |
| slack-worker | worker | 61.3s | ✓ |
| triage | worker | 17.4s | ✓ |
| triage_llm_ranking | decision | 29.8s | ✓ |
| deep_dive_pass_1 | worker | 209.1s | ✓ |
| follow_up_check | decision | 12.2s | ✓ |
| deep_dive_pass_2 | worker | 126.5s | ✓ |
| follow_up_check | decision | 12.1s | ✓ |
| deep_dive_pass_3 | worker | 99.8s | ✓ |
| cross_validation | worker | 21.9s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I58UQQ9EFYDUA|#141266 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 8.784530386740332 dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-api|here> :package: Showing the last alert only out of 16 total. Visit <https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I58UQQ9EFYDUA|the plugin page> to see them all. *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I58UQQ9EFYDUA|#141266 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 8.784530386740332 dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> :package: Showing the last alert only out of 16 total. Visit <https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I58UQQ9EFYDUA|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T00:47:53.113Z*