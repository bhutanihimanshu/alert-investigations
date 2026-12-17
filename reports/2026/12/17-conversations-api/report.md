# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-17-a8ba2c81
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-17T17:09:10.564Z
**Status**: delivering

## Root Cause

**Summary**: Metrics and application logs support elevated enhance endpoint failures associated with model retry exhaustion, empty outputs and a deadline. This establishes a plausible proximate failure path, but not the underlying provider or application defect. Retrieve sanitized generation telemetry and complete metrics for the actual alert window before assigning root cause.
**Confidence**: low
**Category**: undetermined_model_call_failure

## Triage

**Primary Anomaly**: error_spike
**Details**: POST /conversations/copilot/enhance recorded 16/573 requests as 5xx (2.79%) versus 0.122% over seven days; metrics are partial and do not verify the alert's 8% evaluation window. Service logs peaked at 615 ERROR entries/min at 22:31 IST, with 2,842 grammar timeout and 586 OAuth limiter timeout entries across the surrounding ten minutes. These are log counts, not unique endpoint failures. CPU saturation and deployment causality remain unproven.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the Copilot model-failure direction remains correct: 13 retry-exhaustion 502s, three empty-output 502s, and one model-deadline 504 are correlated.

Root cause still needs sanitized nested provider errors, upstream status and retry/stream timing; finish reasons and cleanup behavior for empty outputs; and complete metrics plus the live rule to verify 8%. Grammar/OAuth, CPU saturation, and deployment causality remain unproven.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Partial metrics show 16/573 enhance requests returned 5xx (2.79%), versus 0.122% over seven days. Supports elevated endpoint failures, not their underlying cause. | ✓ |
| Copilot application logs | Reported failures comprise 13 retry-exhaustion 502s, three empty-output 502s and one deadline 504. Supports the model-call failure path; provider status and nested causes remain unknown. | ✓ |
| Local source inspection | Code supports separate SDK retries and output-quality retries, plus empty-output rejection. Deployed revision and incident-specific cleanup behavior were not verified. | ✓ |
| Slack | Confirms an alert reporting 8% 5xx, but contains no independent diagnosis or resolution. | ✗ |
| Kubernetes | Access failed; pod health, resource limits, scaling and deployment timing could not corroborate or falsify infrastructure explanations. | ✗ |

### Discrepancies
- The reported 8% was not reproduced: metrics were partial and the actual evaluation rule/window was unavailable.
- The 16 metric errors and 17 logged enhance failures cover different windows; request-level reconciliation is missing.
- Grammar and OAuth timeout counts are service-wide log entries, not independently attributed enhance failures.
- CPU saturation, traffic-driven capacity exhaustion and deployment causality are unproven; cross-channel infrastructure correlation was not completed.
- Falsification remains incomplete: provider errors, finish reasons, raw versus cleaned output lengths and stream timings are needed to distinguish upstream failure from local processing. Missing traces do not exclude either explanation.

## Deep Dive Findings

{
  "status": "partially_verified",
  "summary": "Copilot model failures remain the supported failure path. This pass confirms retry and cleanup behavior in local source, but does not establish the underlying provider failure or verify the alert's 8%.",
  "new_findings": [
    {
      "finding": "Provider retries and output-quality retries are separate.",
      "evidence": "AI_MAX_RETRIES=1 controls SDK retries. Empty first output raises 502 before the writer's quality-retry branch; that branch only retries merge-field or SMS-length problems.",
      "source": "apps/conversations/src/common/ai/openai.provider.ts:13; apps/conversations/src/copilot/llm/copilot.writer.ts:66",
      "limitation": "Local source; deployed revision unverified."
    },
    {
      "finding": "Cleanup can turn nonempty provider output into empty output.",
      "evidence": "cleanModelOutput trims whitespace and strips wrapping quotes and selected prefixes. A quote-only response can become empty.",
      "source": "apps/conversations/src/copilot/postprocess/post-processor.ts:13",
      "limitation": "No incident-specific raw-output length, cleaned-output length or finish reason was recovered. Cleanup causality remains unproven."
    },
    {
      "finding": "Existing failure logs cannot distinguish retry establishment failures from stream-consumption failures.",
      "evidence": "The wrapper preserves the first onError exception but logs only top-level error name/status and total elapsed time. It awaits stream.text and stream.usage without recording finish reason or separate stream timings.",
      "source": "apps/conversations/src/copilot/llm/enhance.llm.ts:45"
    },
    {
      "finding": "Langfuse is the next relevant telemetry source.",
      "evidence": "Local configuration samples Copilot traces at 100%, with dedicated Langfuse integration. Tracing becomes disabled when configuration is missing or invalid. A bounded ClickHouse search returned no matching AI/OpenAI spans.",
      "limitation": "Live Langfuse configuration and incident traces were not accessed. Zero matching ClickHouse rows does not establish absence of provider telemetry."
    }
  ],
  "live_checks": {
    "copilot_logs_1659_to_1710_utc": {
      "model_call_failed": 14,
      "enhance_failed": 17,
      "enhance_done": 517,
      "cancelled_by_client": 8,
      "note": "Log-entry counts, not a complete HTTP denominator. JSONExtractKeys returned empty arrays, so this query did not establish nested field availability."
    },
    "alert_rule": "Grafana /api/prometheus/ber8nnhvgsjy8f/api/v1/rules returned groups: [].",
    "reported_8_percent_verified": false,
    "complete_metrics": "Not recovered in this pass."
  },
  "causality": {
    "supported_from_previous_pass": "13 retry-exhaustion 502s, three empty-output 502s and one deadline 504.",
    "unresolved": "Nested provider status/cause, finish reasons and stream timing.",
    "not_established": ["Grammar/OAuth causality", "CPU saturation", "Deployment causality"]
  },
  "next_actions": [
    "Retrieve sanitized Langfuse generation metadata for the affected request IDs: nested error types/statuses, retry reason, finish reason and timings.",
    "Compare raw and cleaned output lengths without exposing prompts or output content.",
    "Retrieve the actual evaluator rule and complete metrics for its exact evaluation window."
  ],
  "log_queries_used": [
    "SELECT log, arraySort(groupUniqArrayArray(JSONExtractKeys(json_payload))) AS keys, count() n FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-17 16:59:00' AND timestamp < '2026-12-17 17:10:00' AND deployment_name='conversations-api' AND log LIKE '[COMPOSER-COPILOT]%' GROUP BY log LIMIT 20",
    "SELECT ScopeName, SpanName, count() n, groupUniqArray(SpanAttributes['http.response.status_code']) statuses FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-17 17:00:00' AND Timestamp < '2026-12-17 17:05:00' AND ServiceName='conversations-api' AND (SpanName LIKE '%ai.%' OR SpanName LIKE '%openai%' OR SpanAttributes['server.address'] LIKE '%openai%') GROUP BY ScopeName, SpanName LIMIT 15"
  ],
  "log_explorer_urls": [],
  "alert_url": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797527350564149",
  "limitations": [
    "Historical DB query failed because investigation_runs lacks the supplied state_snapshot column.",
    "Delegation failed because the agent context could not load.",
    "No validated incident-specific log explorer URL generated."
  ],
  "access": "Grafana CLI using saved browser session; /api/org validated. Read-only ClickHouse queries and local source inspection. No production changes or messages posted."
}

## Evidence

### Dashboards (incident window)
- [5XX percentage — conversations-api copilot enhance; elevated endpoint errors](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1797526653000&to=1797527553000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fcopilot%2Fenhance&var-pod_name=All&viewPanel=14)
- [Request totals by status — copilot enhance; 16 errors among 573 requests](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1797526653000&to=1797527553000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fcopilot%2Fenhance&var-pod_name=All&viewPanel=6)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-api%22%0Aseverity%3E%3DERROR%0AtextPayload%3A%22Grammar%20check%20took%20too%20long%22;timeRange=2026-12-17T16%3A56%3A00Z%2F2026-12-17T17%3A06%3A00Z?project=highlevel-backend)

### Related incidents
- [Conversations production pipeline 1890 aborted — 17 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1797504669769139)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 774.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.0s | ✓ |
| grafana-worker | worker | 82.4s | ✓ |
| kubectl-worker | worker | 53.8s | ✓ |
| log-explorer-worker | worker | 94.0s | ✓ |
| slack-worker | worker | 74.7s | ✓ |
| triage | worker | 15.2s | ✓ |
| triage_llm_ranking | decision | 37.3s | ✓ |
| deep_dive_pass_1 | worker | 173.2s | ✓ |
| follow_up_check | decision | 12.5s | ✓ |
| deep_dive_pass_2 | worker | 111.9s | ✓ |
| follow_up_check | decision | 11.5s | ✓ |
| deep_dive_pass_3 | worker | 85.3s | ✓ |
| cross_validation | worker | 19.6s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVT9ENF4YFC7I|#143837 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=6279226703760453650|source>*) app: conversations-api route: /conversations/copilot/enhance method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 8 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVT9ENF4YFC7I|#143837 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=6279226703760453650|source>*) app: conversations-api route: /conversations/copilot/enhance method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 8 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-17T17:21:23.062Z*