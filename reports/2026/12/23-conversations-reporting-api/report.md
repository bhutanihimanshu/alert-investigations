# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-23-aa01e466
**Workload**: conversations-reporting-api
**Container**: conversations-reporting-api
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-23T04:16:23.577Z
**Status**: delivering

## Root Cause

**Summary**: OpenSearch search rejections are a verified reporting failure mechanism, and HTTP metrics independently establish an error anomaly. Their temporal and request-level causal connection remains incomplete. Resync-driven saturation is unproven; source inspection weakens the proposed direct retry-amplification mechanism. Confirm incident-time rejection-to-HTTP correlation and deployed resync behavior before assigning an initiating cause.
**Confidence**: low
**Category**: dependency_search_rejection_initiating_cause_unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: HTTP 5xx reached 5.67/s (1.902%) across two production clusters at 09:45 IST. Logs recorded 334 explicit OpenSearch rejected_execution_exception entries during 09:25–09:35 IST, establishing search rejection as a failure mechanism. Candidate inv-2026-12-10-6c9d17c5 is a plausible precedent, but current contact-resync traffic, node concentration and OOMs are unverified. Metrics are partial; log coverage differs, and the log peak precedes the metric evaluation by 15 minutes.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The OpenSearch saturation direction remains correct: search rejections are verified, but resync’s initiating role, CPU saturation and OOMs remain unproven.

Need incident-time node-to-shard mapping and slow-search/thread diagnostics, plus resync trigger/publish history, deployed configuration, retry/redelivery rates and actual reporting-call concurrency correlated with rejection onset.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | HTTP 5xx reached 5.67/s (1.902%) across two clusters at 09:45 IST, confirming an error anomaly. Partial responses and missing dependency metrics prevent attribution to OpenSearch saturation. | ✓ |
| Application logs | 334 explicit OpenSearch rejection records during 09:25–09:35 IST establish failed searches. Unique failed requests and their contribution to the later HTTP 5xx anomaly remain unverified. | ✓ |
| Source inspection | Current resync code conditionally fetches reporting enrichment and skips failed groups without propagating an error. This weakens direct reporting-failure-to-Pub/Sub-retry amplification; the deployed revision is unverified. | ✗ |
| Slack context | The original alert reports Elasticsearch degradation, while automated commentary claims healthy dependencies. Neither provides independent confirmation of the initiating cause; no human-confirmed RCA was found. | ✗ |

### Discrepancies
- The log peak at 09:30 IST precedes the metric evaluation at 09:45 IST by 15 minutes; aligned time series and metric lookback windows are needed to establish causality.
- Cloud Monitoring and ClickHouse have unreconciled coverage; log records cannot be equated with failed requests.
- Slack automated analysis conflicts with the original dependency alert and must not count as independent corroboration.
- Resync initiation, reporting concurrency, retry rates, rejecting nodes, shard placement, CPU saturation and OOMs remain unverified.
- Kubernetes access failed. Available metrics show zero preceding-hour restarts, but do not establish complete pod health or exclude deployment changes.

## Deep Dive Findings

{
  "status": "partial_causal_chain",
  "summary": "Source inspection narrows the retry hypothesis: reporting enrichment failures are logged and skipped, rather than propagated by the resync builder. Resync initiation, actual concurrency and node-specific search saturation remain unverified.",
  "findings": [
    {
      "finding": "Reporting requests are conditional on selected refresh groups, not necessarily issued for every resync event.",
      "evidence": "Builder parses metadata.refreshEntityFields and returns without entity enrichment when the selection is empty. Deleted contacts also return before enrichment.",
      "source": "https://github.com/GoHighLevel/core-crm-contacts-indexing-workers/blob/main/apps/contact-resync/internal/resync/builder.go",
      "limitation": "Current main source was inspected; incident-time deployed revision remains unverified."
    },
    {
      "finding": "An enrichment failure alone does not establish Pub/Sub retry amplification.",
      "evidence": "entityrefresh.Derive records source failures, logs 'source fetch failed; skipping its groups', skips failed groups and returns documents without an error. Builder subsequently returns those documents with nil error.",
      "assessment": "This argues against reporting failures directly causing a resync nack through this builder path. Shared-client retries and failures elsewhere in processing remain possible.",
      "source": "https://github.com/GoHighLevel/core-crm-contacts-indexing-workers/blob/main/commons/domain/entityrefresh/derive.go"
    },
    {
      "finding": "The attempted worker-log searches returned no rows.",
      "evidence": "Exact workload search in the servers table during 09:15–09:35 IST and resync-name discovery in fluentLogsAllClusters during 09:25–09:35 IST both returned zero rows.",
      "assessment": "These queries do not establish that the worker was inactive. Workload naming and log-table coverage remain unresolved."
    }
  ],
  "root_cause": {
    "confirmed_from_supplied_context": "OpenSearch search rejections were a reporting failure mechanism.",
    "initiating_cause": null,
    "confidence": "low",
    "unresolved": [
      "Incident-time shard placement, rejecting-node identity and slow-search/thread diagnostics.",
      "Resync publisher/job trigger history and publish/redelivery rates.",
      "Deployed revision/configuration, shared HTTP retry policy and measured in-flight reporting calls."
    ]
  },
  "log_queries_used": [
    "SELECT toStartOfMinute(timestamp) minute, log_level, count() n FROM prod_logs.fluentLogsServersNewCluster WHERE timestamp>='2026-12-23 03:45:00' AND timestamp<'2026-12-23 04:05:00' AND deployment_name='core-crm-contact-resync-worker' GROUP BY minute,log_level ORDER BY minute",
    "SELECT deployment_name,count() n FROM prod_logs.fluentLogsAllClusters WHERE timestamp>='2026-12-23 03:55:00' AND timestamp<'2026-12-23 04:05:00' AND deployment_name LIKE '%resync%' GROUP BY deployment_name"
  ],
  "log_explorer_urls": [],
  "limitations": [
    "Grafana saved-session CLI authentication succeeded; ClickHouse and GitHub reads were read-only.",
    "Parallel-agent launch failed with a thread-store error.",
    "No historical shard snapshots or slow-thread evidence were retrieved; current shard placement would not prove incident-time placement.",
    "No production changes, messages or additional orchestrator investigations were made."
  ],
  "next_action": "Resolve the worker's actual log table and deployed revision, then correlate refresh-group selection and publish/redelivery metrics with rejection onset before attributing the incident to resync.",
  "memory_citation": ""
}

## Evidence

### Dashboards (incident window)
- [HTTP errors and traffic — conversations-reporting-api across both production clusters](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-container=conversations-reporting-api&var-cluster=servers-usc1-prd-cluster&var-cluster=web-users-servers-usc1-prd-cluster&var-method=All&var-route=All&var-pod_name=All&from=1797988500000&to=1798006500000&viewPanel=1)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22conversations-reporting-api%22%0Aseverity%3E%3DERROR%0A%28textPayload%3A%22search_phase_execution_exception%22%20OR%20jsonPayload.message%3A%22search_phase_execution_exception%22%29;timeRange=2026-12-23T03%3A55%3A00Z%2F2026-12-23T04%3A05%3A00Z?project=highlevel-backend)

### Related incidents
- [Production build 1902 succeeded for conversations-reporting — 19 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1797665157279219)
- [Automated checks report traffic surge and contacts 5xx concentration — 23 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797999408249029)
- [Balaji requests investigation — 23 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797999453757059)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 696.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.0s | ✓ |
| grafana-worker | worker | 90.8s | ✓ |
| kubectl-worker | worker | 56.0s | ✓ |
| log-explorer-worker | worker | 97.3s | ✓ |
| slack-worker | worker | 61.2s | ✓ |
| triage | worker | 16.0s | ✓ |
| triage_llm_ranking | decision | 33.4s | ✓ |
| deep_dive_pass_1 | worker | 123.2s | ✓ |
| follow_up_check | decision | 11.1s | ✓ |
| deep_dive_pass_2 | worker | 103.3s | ✓ |
| follow_up_check | decision | 10.1s | ✓ |
| deep_dive_pass_3 | worker | 71.2s | ✓ |
| cross_validation | worker | 19.8s | ✓ |

## Alert Context

```
||:warning: warning *[svc_err] conversations-reporting-api: 2.9% of requests/messages failing in traces (386 in 10 min; same time last week 0.0%)* Why it fired (rule in anomaly/rules.py, values at the peak): ✓ error spans in 10 min: 386 &gt;= 50.0 ✓ error share: 3% &gt;= 1% ✓ error share vs last week: 3% &gt;= 0% ✓ held for 2 consecutive runs (10 min) Traces, last 10 min vs same time last week: Endpoints that got worse: - GET /conversations-reporting/emails/aggregate: 2.4% errors (181 in 10 min, was 0.00%), p95 3.3 s (was 339 ms) - trace eefc0f7b801f96679192e7fe92e1ff06 - POST /conversations-reporting/contacts: 3.7% errors (62 in 10 min, was 0.00%), p95 3.9 s (was 119 ms) - trace 8d9675781bf1cd0ac97ae0be5f885d1a - POST /conversations-reporting/dashboard/:type: p95 2.7 s (was 341 ms) - trace 00b92d7cb0d020d729ce4133d3002e94 Dependencies that got worse: - <http://vpc-conversations-reporting-prod-swt5pr6aj735zbhrcqbdkpj4zu.us-east-1.es.amazonaws.com|vpc-conversations-reporting-prod-swt5pr6aj735zbhrcqbdkpj4zu.us-east-1.es.amazonaws.com>: 2.5% errors (254 in 10 min, was 0.00%), p95 3.4 s (was 294 ms) - trace eefc0f7b801f96679192e7fe92e1ff06 Blast radius: 6 direct callers, 90 services within 2 hops. Top callers: internal-gateway 259/s, emails-api 10/s, public-gateway 5.6/s, bulk-actions-api 1.4/s, email-isv-api 0.6/s <https://grafana.platform.prd.msgsndr.net/explore?orgId=1&amp;schemaVersion=1&amp;panes=%7B%22a%22%3A%7B%22datasource%22%3A%22ber8nnhvgsjy8f%22%2C%22queries%22%3A%5B%7B%22refId%22%3A%22A%22%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ber8nnhvgsjy8f%22%7D%2C%22expr%22%3A%22sum%20by%20%28response_code%2C%20response_flags%29%20%28rate%28istio_requests_total%7Bsource_workload%3D%5C%22istio-ingress-web-devops-prd%5C%22%2Cdestination_workload%3D%5C%22conversations-reporting-api%5C%22%2Cresponse_code%3D~%5C%225..%5C%22%7D%5B5m%5D%29%29%22%2C%22legendFormat%22%3A%225xx/s%20%7B%7Bresponse_code%7D%7D%20%7B%7Bresponse_flags%7D%7D%22%2C%22range%22%3Atrue%7D%2C%7B%22refId%22%3A%22B%22%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ber8nnhvgsjy8f%22%7D%2C%22expr%22%3A%22sum%28rate%28istio_requests_total%7Bsource_workload%3D%5C%22istio-ingress-web-devops-prd%5C%22%2Cdestination_workload%3D%5C%22conversations-reporting-api%5C%22%2Cresponse_code%3D~%5C%225..%5C%22%7D%5B5m%5D%20offset%201w%29%29%22%2C%22legendFormat%22%3A%225xx/s%20same%20time%20last%20week%22%2C%22range%22%3Atrue%7D%2C%7B%22refId%22%3A%22C%22%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ber8nnhvgsjy8f%22%7D%2C%22expr%22%3A%22sum%28rate%28istio_requests_total%7Bsource_workload%3D%5C%22istio-ingress-web-devops-prd%5C%22%2Cdestination_workload%3D%5C%22conversations-reporting-api%5C%22%7D%5B5m%5D%29%29%22%2C%22legendFormat%22%3A%22all%20req/s%22%2C%22range%22%3Atrue%7D%5D%2C%22range%22%3A%7B%22from%22%3A%221797988500000%22%2C%22to%22%3A%221798006500000%22%7D%7D%7D|Graph in Grafana> _anomaly-checker · svc_err:conversations-reporting-api:1797999300_ warning [svc_err] conversations-reporting-api: 2.9% of requests/messages failing in traces (386 in 10 min; same time last week 0.0%) Why it fired (rule in anomaly/rules.py, values at the peak): ✓ error spans in 10 min: 386 >= 50.0 ✓ error share: 3% >= 1% ✓ error share vs last week: 3% >= 0% ✓ held for 2 consecutive runs (10 min) Traces, last 10 min vs same time last week: Endpoints that got worse: - GET /conversations-reporting/emails/aggregate: 2.4% errors (181 in 10 min, was 0.00%), p95 3.3 s (was 339 ms) - trace eefc0f7b801f96679192e7fe92e1ff06 - POST /conversations-reporting/contacts: 3.7% errors (62 in 10 min, was 0.00%), p95 3.9 s (was 119 ms) - trace 8d9675781bf1cd0ac97ae0be5f885d1a - POST /conversations-reporting/dashboard/ p95 2.7 s (was 341 ms) - trace 00b92d7cb0d020d729ce4133d3002e94 Dependencies that got worse: - vpc-conversations-reporting-prod-swt5pr6aj735zbhrcqbdkpj4zu.us-east-1.es.amazonaws.com : 2.5% errors (254 in 10 min, was 0.00%), p95 3.4 s (was 294 ms) - trace eefc0f7b801f96679192e7fe92e1ff06 Blast radius: 6 direct callers, 90 services within 2 hops. Top callers: internal-gateway 259/s, emails-api 10/s, public-gateway 5.6/s, bulk-actions-api 1.4/s, email-isv-api 0.6/s Graph in Grafana anomaly-checker · svc_err 1797999300
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-23T04:28:40.193Z*