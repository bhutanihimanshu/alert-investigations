# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-16-d2433956
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-16T12:17:55.575Z
**Status**: delivering

## Root Cause

**Summary**: Elasticsearch message-search failures are the leading explanation for some route HTTP 500s. The supplied trace account supports one too_many_clauses failure, but neither the mechanism exceeding 1,024 clauses nor the dominant cause of the 7.07% alert is established.
**Confidence**: low
**Category**: suspected_elasticsearch_query_or_mapping_failure

## Triage

**Primary Anomaly**: error_spike
**Details**: conversations-isolated-api recorded 180 message-search ES failures across 43 locations during 17:38–17:48 IST. Representative errors show PhraseQuery failing because body.full lacks indexed positions. This is the leading explanation for POST /conversations/message-search 5XX, but HTTP-response attribution remains unverified. Grafana's partial measurements are from a later window; resource saturation is unproven.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the Elasticsearch `too_many_clauses` direction remains correct: even the three-character query `"ãna"` produced a confirmed HTTP 500. Why it exceeds 1,024 clauses remains unverified.

Need the deployed image/commit, live index mappings/analyzers, and `_analyze` plus query-rewrite results for the captured request. To reconcile 2.49% with 7.07%, also need the alert evaluation timestamp, deployed expression, and matching metric totals. Redis causation remains unproven.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Application logs | 180 message-search Elasticsearch failures affected 43 locations during 17:38–17:48 IST. Samples show PhraseQuery failures because body.full lacks indexed positions; HTTP attribution for these failures is unverified. | ✓ |
| Deep-dive trace evidence | The supplied prior-pass account links trace c0a0036e-aa93-43de-b8aa-58b285bf0f31 to too_many_clauses and HTTP 500 for query "ãna". This was not independently reverified and differs from the missing-position errors. | ✓ |
| Grafana | Partial metrics show elevated route 5XX at 22:18 IST, several hours after the log window. They support ongoing errors but cannot corroborate incident-window causation. | ✗ |
| Slack | Confirms a reported 7.07% alert against a 1% threshold; provides no human diagnosis. The deployment discussion names a different workload. | ✗ |
| Kubernetes and image provenance | Pod-health checks were blocked. Historical metrics identify a candidate image, but neither the failing pod nor deployed commit was established. | ✗ |

### Discrepancies
- Missing indexed positions and too_many_clauses are distinct Elasticsearch failure mechanisms; their respective contributions to HTTP 500s are unknown.
- The reported 7.07%, ten-minute HTTP-log ratio of 2.49%, and later partial Grafana value of 1.93% use unreconciled windows and denominators.
- No two independent sources establish the complete incident-window causal chain. Repeated summaries of prior trace evidence are not independent confirmation.
- Falsification remains incomplete: match incident-window HTTP 500 traces to each Elasticsearch error class and compare their time-bucketed counts with route totals. Live mappings and query rewrites are needed to test the clause-expansion hypothesis.
- Redis causation, resource saturation, deployment causation and recovery remain unverified; the supplied GCP evidence URL was not validated.

## Deep Dive Findings

{
  "status": "partial",
  "summary": "Recovered an incident-window image digest. The deployed commit and mechanism expanding \"ãna\" beyond 1,024 clauses remain unverified.",
  "findings": [
    {
      "finding": "Historical pod metrics identify the workload image at 17:40 IST on 2026-12-16.",
      "image": "gcr.io/highlevel-backend/marketplace-conversations@sha256:10f65d58025d38501ca2071e29c124e7bca3ff708c36cd05111e246a4b2f3a35",
      "evidence": "kube_pod_container_info returned this image_spec for conversations-isolated-api pods in servers-usc1-prd-cluster and web-users-servers-usc1-prd-cluster. GCR independently confirmed the digest exists.",
      "limitations": "Metrics returned isPartial=true. The failing trace was not matched to a specific pod. Registry tags green/latest do not establish the commit or deployment time; its epoch timestamp is unusable.",
      "confidence": "medium"
    },
    {
      "finding": "The live message-search Elasticsearch configuration remains unavailable.",
      "evidence": "Local conversation-messages.ts obtains its client from ELASTICSEARCH_CONVERSATION_MESSAGES_URL. Grafana datasource discovery exposed a monitoring Elasticsearch endpoint, but no identified message-search endpoint.",
      "limitations": "No live mappings, analyzer settings, _analyze results or query rewrites were obtained. Local source is not verified against the deployed image."
    },
    {
      "finding": "The 7.07% alert value remains unreconciled.",
      "evidence": "The VictoriaMetrics datasource /api/v1/rules lookup yielded no matching 5XXPercentagePerAPI rule.",
      "limitations": "This does not establish that the rule is absent. Its evaluation timestamp, deployed expression and matching metric totals remain unknown. The supplied 2.49% represents ten-minute HTTP log counts."
    }
  ],
  "causal_assessment": {
    "prior_evidence": "The supplied previous pass connects trace c0a0036e-aa93-43de-b8aa-58b285bf0f31 to too_many_clauses and HTTP 500.",
    "unresolved": "Why this short query exceeds 1,024 clauses.",
    "recommendation": "Resolve the image digest to build provenance, then obtain the affected indices' mappings and read-only analysis/rewrite results using the deployed query.",
    "unsupported_actions": "No clause-limit increase or Redis change is justified by the evidence collected."
  },
  "metric_queries_used": [
    {
      "query": "kube_pod_container_info{container=\"conversations-isolated-api\"}",
      "evaluation_time_utc": "2026-12-16T12:10:00Z",
      "datasource_uid": "ber8nnhvgsjy8f"
    }
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "access": "Existing authenticated Grafana CLI session; /api/org validated. Read-only GCR access through gcloud.",
  "limitations": [
    "Parallel delegation failed because the executor could not load the agent thread.",
    "No new application-log verification was performed in this pass."
  ],
  "changes_made": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-isolated-api%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D%22%5BMessageSearchService%5D%20ES%20search%20failed%22;timeRange=2026-12-16T12%3A08%3A00Z%2F2026-12-16T12%3A18%3A00Z?project=highlevel-backend)

### Related incidents
- [Recent conversations-api production deployment reported; sanity passed](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1797399590380919)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 746.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.4s | ✓ |
| grafana-worker | worker | 70.6s | ✓ |
| kubectl-worker | worker | 63.0s | ✓ |
| log-explorer-worker | worker | 119.8s | ✓ |
| slack-worker | worker | 55.7s | ✓ |
| triage | worker | 14.3s | ✓ |
| triage_llm_ranking | decision | 37.6s | ✓ |
| deep_dive_pass_1 | worker | 161.8s | ✓ |
| follow_up_check | decision | 10.2s | ✓ |
| deep_dive_pass_2 | worker | 92.5s | ✓ |
| follow_up_check | decision | 12.1s | ✓ |
| deep_dive_pass_3 | worker | 83.4s | ✓ |
| cross_validation | worker | 23.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8X3Z4C756KIL|#143675 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=15741449573603176627|source>*) app: conversations-isolated-api route: /conversations/message-search method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-isolated-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 7.07070707070707 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-isolated-api|here> :package: Showing the last alert only out of 7 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8X3Z4C756KIL|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8X3Z4C756KIL|#143675 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=15741449573603176627|source>*) app: conversations-isolated-api route: /conversations/message-search method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-isolated-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 7.07070707070707 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-isolated-api|here> :package: Showing the last alert only out of 7 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8X3Z4C756KIL|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-16T16:56:32.171Z*