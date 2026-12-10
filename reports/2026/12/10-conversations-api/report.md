# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-10-b19461b2
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-10T16:15:43.852Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. Provider slowdown or deadline expiry is plausible but unconfirmed. Current evidence cannot distinguish it from provider/fallback errors, Redis-limiter failures or a deployment contribution. Collector failures are not evidence of a production outage.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: The alert reports 1.684% 5xx on POST /conversations/grammar/check in conversations-api against a 1% threshold; route counts remain unverified. Container-wide ERROR volume peaked at 129/min versus a baseline median of 51/min at 21:37 IST, but attribution to this route is unconfirmed. Grafana, Kubernetes and log-entry access were blocked.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct; deadline expiry is plausible but unconfirmed. Historical incidents do not establish today’s cause.

Need route-specific request/5xx counts for the alert window, status/latency breakdowns, WARN/error logs, failing traces with upstream timings, and incident pod revisions to distinguish provider, deadline, fallback, Redis limiter, and authentication failures.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Access blocked. The reported 1.684% 5xx rate has no independently verified request count, error count or latency breakdown. | ✗ |
| Cloud Monitoring and logs | Container-wide ERROR volume peaked at 129/min versus a 51/min baseline, approximately nine minutes before the alert. Log access was denied; attribution to grammar-check remains unproven. | ✗ |
| Kubernetes | Access blocked; incident revision, restarts, resource pressure and deployment timing remain unverified. | ✗ |
| Slack | The current alert was acknowledged without diagnostic replies. Earlier provider-timeout reports support a hypothesis, not today's causal chain. | ✗ |
| Source inspection | Inspected code permits timeout-driven 504s, provider/fallback-driven 503s and Redis-limiter-driven 503s. The incident's deployed revision and executed failure path are unknown. | ✗ |

### Discrepancies
- No two independent sources establish a current causal chain; agrees=false indicates insufficient corroboration, not contradictory evidence.
- Container-wide log spikes cannot establish route-specific failures; the alert evaluation window and absolute 5xx count are unknown.
- The local checkout has a three-second implementation; a later commit and historical deployment thread describe five seconds. Neither establishes the incident revision.
- Identity skew and cross-container impact were not assessed; supplied false flags do not rule them out. Empty Kubernetes arrays likewise represent unavailable evidence.
- Falsification remains pending: correlate route-specific status, latency and traces with engine and Redis-limiter signatures. Failures before model invocation would contradict provider-timeout attribution; normal upstream timings would weaken provider-slowness attribution.

## Deep Dive Findings

{
  "status": "blocked",
  "root_cause": null,
  "confidence": "low",
  "summary": "No new incident telemetry was accessible. Source inspection distinguishes timeout, provider/fallback and Redis failure paths but does not establish which caused this alert.",
  "workload": "conversations-api",
  "route": "POST /conversations/grammar/check",
  "incident_time_ist": "2026-12-10 21:45:43",
  "measurements": {
    "alert_reported_5xx_percent": 1.6837782340862422,
    "request_count": null,
    "absolute_5xx_count": null,
    "status_latency_breakdown": null,
    "upstream_span_timings": null,
    "incident_deployed_revision": null
  },
  "new_findings": [
    {
      "finding": "Local checkout contains the older three-second implementation. Git commit 762fedac1a6 contains the five-second deadline and fallback change; neither proves the incident revision.",
      "source": "https://github.com/GoHighLevel/marketplace-backend/commit/762fedac1a6b6546a4e94259b92efeef2c383b57"
    },
    {
      "finding": "In that commit, primary-model 429 or >=500 errors trigger fallback within the same five-second deadline. Primary timeouts and 401/403 errors do not trigger fallback.",
      "source": "apps/conversations/src/grammar/llm.engine.ts",
      "evidence_type": "source_only"
    },
    {
      "finding": "Engine timeouts map to HTTP 504; other engine failures map to 503. The WARN signature '[GRAMMAR-CHECK] engine failed' includes timedOut, latencyMs, errorName and errorStatus.",
      "source": "apps/conversations/src/grammar/grammar.service.ts:105",
      "evidence_type": "source_only"
    },
    {
      "finding": "Redis limiter failures occur before the model call and return 503 with '[CONVERSATIONS-AI] grammar-check rate limit unavailable'. Exceeding a configured quota returns 429, not 5xx.",
      "source": "apps/conversations/src/common/ai/ai-rate-limiter.ts",
      "evidence_type": "source_only"
    },
    {
      "finding": "Read-only database lookup confirms the December 8 investigation also left provider slowdown and deadline expiry unconfirmed.",
      "source": "inv-2026-12-08-5f542c76",
      "evidence_type": "historical"
    }
  ],
  "access": {
    "path_used": "Existing Grafana CLI session",
    "result": "/api/org validation failed with ECONNRESET during login refresh.",
    "approval_blocker": "The outside-sandbox retry was rejected because the approval request failed.",
    "interpretation": "Collector failure does not establish a production outage."
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "required_next_evidence": [
    "Restore Grafana access, then query production ClickHouse logs and traces.",
    "Obtain route request and 5xx counts over the actual alert evaluation window, grouped by status and latency.",
    "Correlate engine-failure, fallback and Redis-limiter signatures with failing request traces and upstream timings.",
    "Retrieve incident pod image/revision metadata before attributing behavior to PR #39091."
  ],
  "alert_url": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796919343852609"
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22conversations-api%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3A%22%2Fconversations%2Fgrammar%2Fcheck%22;timeRange=2026-12-10T16%3A03%3A00Z%2F2026-12-10T16%3A13%3A00Z?project=highlevel-backend)

### Related incidents
- [Earlier grammar timeouts attributed to OpenAI; recovery reported — 8–9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796747892325669)
- [Grammar timeout and fallback deployment with production sanity — 3 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796287998877399)
- [Conversations production deployment during secret rotation — 10 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796881522117789)
- [Successful production conversations build #1817 before alert — 10 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796907250870719)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 762.8s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 1.8s | ✗ grafana: unknown |
| grafana-worker | worker | 42.0s | ✓ |
| kubectl-worker | worker | 65.7s | ✓ |
| log-explorer-worker | worker | 93.0s | ✓ |
| slack-worker | worker | 152.9s | ✓ |
| triage | worker | 18.2s | ✓ |
| triage_llm_ranking | decision | 41.7s | ✓ |
| deep_dive_pass_1 | worker | 96.3s | ✓ |
| follow_up_check | decision | 13.0s | ✓ |
| deep_dive_pass_2 | worker | 94.2s | ✓ |
| follow_up_check | decision | 15.5s | ✓ |
| deep_dive_pass_3 | worker | 102.1s | ✓ |
| cross_validation | worker | 26.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I3NXYTZC372ED|#142935 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 1.6837782340862422 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I3NXYTZC372ED|#142935 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.6837782340862422 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-10T17:06:08.712Z*