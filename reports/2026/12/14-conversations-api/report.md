# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-14-0f01e441
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-14T15:36:55.603Z
**Status**: delivering

## Root Cause

**Summary**: Root cause is undetermined. Historical AI timeout recurrence is plausible, but no current evidence connects a specific failure mechanism to the reported 5xx percentage. Recovery and user impact are unverified.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: The alert reports 1.3323% 5xx versus a 1% threshold on POST /conversations/grammar/check in conversations-api at 21:06:55 IST on 14 Dec. Current error counts, baseline, resource health and recovery remain unverified because metrics, logs and Kubernetes access failed. CRM-conversations is the owner label; its empty histogram does not establish zero errors. Historical grammar incidents suggest AI deadline or stream failures, but no current causal match is confirmed.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct; no evidence points elsewhere, but the root cause is unconfirmed.

Need incident-window grammar WARN diagnostics, Redis-limiter ERROR logs, per-minute request/5xx counts, failure latency, and the deployed revision to distinguish AI timeout, stream/fallback, and Redis failures. Baseline and recovery also remain unverified; restore Grafana/ClickHouse and Kubernetes read access to obtain this evidence.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Reports 1.3323% 5xx on POST /conversations/grammar/check at 21:06:55 IST. No current diagnosis or recovery confirmation; historical AI timeouts provide only a hypothesis. | ✗ |
| Grafana | Access failed; absolute request/error counts, latency, baseline and resource pressure are unverified. | ✗ |
| Application logs | Incident logs were unavailable. The empty histogram queried CRM-conversations instead of conversations-api and cannot establish absence of errors. | ✗ |
| Kubernetes | Access failed; deployed revision, pod health and deployment overlap remain unknown. | ✗ |
| Local source inspection | Identifies possible AI timeout, engine failure and Redis-limiter failure paths, but the November 24 checkout predates the reported December timeout/fallback fix. | ✗ |

### Discrepancies
- No proposed cause has support from two independent incident-window sources; agrees=false indicates missing corroboration, not demonstrated contradiction.
- Triage labels an error spike, but only a reported threshold breach is established; absolute counts and baseline are unknown.
- Local three-second timeout behavior differs from Slack's reported deployed five-second timeout and fallback; current production behavior is unverified.
- Empty results and false infrastructure/skew flags represent unavailable or unassessed evidence, not negative findings.
- Falsification remains incomplete: incident WARN/ERROR diagnostics and per-minute 5xx/latency correlation are needed to distinguish AI failures from Redis-limiter failures or a small request denominator.

## Deep Dive Findings

{
  "status": "blocked",
  "pass": 3,
  "workload": "conversations-api",
  "route": "POST /conversations/grammar/check",
  "incident_time_ist": "2026-12-14T21:06:55+05:30",
  "root_cause": null,
  "confidence": "low",
  "findings": [
    "Grafana session validation through the existing authenticated script again failed with ECONNRESET. Incident logs and metrics remain unavailable.",
    "Local source distinguishes AI timeout failures (504) from other engine failures (503), logging '[GRAMMAR-CHECK] engine failed' at WARN with timedOut, latencyMs, errorName and errorStatus.",
    "The grammar Redis limiter executes before the AI call. Redis failures log '[CONVERSATIONS-AI] grammar-check rate limit unavailable' at ERROR and return 503; ordinary quota exhaustion returns 429.",
    "The inspected checkout is commit 5c038e5c0e7395b11222bcf019246b16391c286c, dated November 24. It contains a three-second timeout and no backup-model path in the grammar engine, so it cannot verify the reported December production fix or current deployed behavior.",
    "The local December 10 grammar investigation remains low-confidence and human-unconfirmed. Historical AI timeout reports do not establish this incident's cause."
  ],
  "measurements": {
    "requests_per_minute": null,
    "5xx_per_minute": null,
    "failure_latency": null,
    "deployed_revision": null,
    "baseline": null,
    "recovery": null
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "source_urls": [
    "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797262615603059"
  ],
  "next_action": "Restore read access to Grafana/ClickHouse and Kubernetes. Retrieve grammar WARN diagnostics, limiter ERROR logs, route request/5xx counts and failure latency for 15:21:55–15:36:55 UTC; verify the deployed revision and compare baseline/recovery.",
  "approval_blocker": "Automatic approval review rejected the outside-sandbox read-only Grafana validation retry with 'approval request failed'."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-api%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3A%22%2Fconversations%2Fgrammar%2Fcheck%22;timeRange=2026-12-14T15%3A21%3A55Z%2F2026-12-14T15%3A36%3A55Z?project=highlevel-backend)

### Related incidents
- [Same route: team reports AI timeouts and recovery — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796919343852609)
- [Grammar timeout/fallback change and production sanity — 3 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796287998877399)
- [TikTok API deployment with Conversations sanity — 14 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796979804590609)
- [Nearby Twilio worker CPU alert; NAT migration suspected — 14 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797261416356339)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 598.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 9.5s | ✗ grafana: unknown |
| grafana-worker | worker | 36.6s | ✓ |
| kubectl-worker | worker | 56.2s | ✓ |
| log-explorer-worker | worker | 60.6s | ✓ |
| slack-worker | worker | 87.9s | ✓ |
| triage | worker | 15.6s | ✓ |
| triage_llm_ranking | decision | 40.7s | ✓ |
| deep_dive_pass_1 | worker | 88.3s | ✓ |
| follow_up_check | decision | 12.1s | ✓ |
| deep_dive_pass_2 | worker | 80.5s | ✓ |
| follow_up_check | decision | 22.2s | ✓ |
| deep_dive_pass_3 | worker | 68.1s | ✓ |
| cross_validation | worker | 19.8s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I7653KSX8CQMA|#143392 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.3323464100666171 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I7653KSX8CQMA|#143392 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.3323464100666171 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-14T15:47:36.232Z*