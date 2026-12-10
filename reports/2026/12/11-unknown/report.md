# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-10-6c9d17c5
**Workload**: sub-account
**Container**: sub-account
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-10T19:11:28.441Z
**Status**: delivering

## Root Cause

**Summary**: On 10 December 2026, contact-resync traffic overwhelmed search capacity concentrated on one conversations-reporting-prod OpenSearch node, producing search failures and reporting API degradation. Secondary application memory pressure and OOM restarts followed. Recovery at 23:11 IST coincided with reduced caller intensity while resync continued. Caller rate/concurrency controls are supported as mitigation; the initiating trigger and reason for node concentration remain unverified.
**Confidence**: high
**Category**: caller_traffic_surge_causing_downstream_search_saturation

## Triage

**Primary Anomaly**: traffic_spike
**Details**: Actual workload is conversations-reporting-api, not sub-account. Contacts traffic peaked at 31,837 requests/min at 23:05 IST, 2.28x the sampled seven-day peak, alongside elevated CPU, latency and 5xx. ERROR logs peaked earlier at 22:57 IST. Slack attributes the incident to contact-resync traffic overloading an Elasticsearch node; caller attribution and Elasticsearch saturation remain unverified. No historical candidate matches the demonstrated mechanism; Unknown-category matches do not justify a shortcut.
**Anomalous**: Yes
**Deep Dive Direction**: Query reporting API errors around 22:57 IST and correlate the onset with contacts traffic, caller identity and Elasticsearch node/shard rejections, queues and latency. Verify whether core-crm-contact-resync-worker generated the surge and whether retries amplified it before recommending caller rate limits. Obtain absolute 5xx counts and pod/resource-limit evidence; aggregate resource usage does not establish saturation. Check recovery across 23:10–23:15 IST and afterward.

## Cross-Validation

**Confidence**: high

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana request metrics | Contact-resync worker accounted for approximately 99.1% of contacts requests. Traffic peaked at 31,837/min; reporting recorded approximately 6,643 service-wide 5xx counter increases. | ✓ |
| OpenSearch node metrics | One reporting node reached 99.37% CPU, a search queue of 1,003, and 1,085,446 new search rejections during 22:44–23:11 IST. Rejections were negligible on other nodes. | ✓ |
| Application logs and handler code | Reporting logged search_phase_execution_exception during the rejection interval. The contacts handler uses the reporting search dependency, supporting the traffic-to-search-failure mechanism. | ✓ |
| Slack incident context | Human attribution identifies the same resync caller and overloaded reporting search node. Reported recovery by 23:15 IST agrees with metrics showing the queue drained and 5xx stopped at 23:11. | ✓ |
| Falsification and recovery checks | Application CPU saturation was not demonstrated. OOM restart metrics appeared after search rejections began, so they cannot explain onset. Recovery while resync continued at lower intensity supports load-dependent saturation. | ✓ |

### Discrepancies
- The workload is conversations-reporting-api; sub-account was incorrectly extracted. Empty results for that name do not establish health.
- The claimed sixfold traffic increase and email-specific 5% errors/70% slow requests were not reproduced. The measured traffic peak was 2.28 times the sampled seven-day maximum.
- ClickHouse contained 919 HTTP 500 records versus approximately 6,643 service-wide 5xx counter increases; coverage and status scope differ.
- OpenSearch SearchLatency did not corroborate the latency spike. Queue, CPU, rejection metrics and application errors support search saturation independently.
- The initiating resync action, tenant/shard concentration, retry amplification and deployment/configuration trigger remain unresolved. Kubernetes/kubelet confirmation of metric-reported OOMs was unavailable.

## Deep Dive Findings

{
  "status": "verified_with_gaps",
  "workload": "conversations-reporting-api",
  "window_ist": "2026-12-10 22:30 to 2026-12-11 00:00",
  "summary": "Contact-resync traffic dominated reporting contacts requests and coincided with concentrated OpenSearch search saturation. Reporting subsequently experienced OOM restarts. Recovery followed reduced caller traffic; retry amplification remains unverified.",
  "findings": [
    {
      "finding": "Caller attribution confirmed",
      "evidence": "sourceContainer=core-crm-contact-resync-worker accounted for approximately 773,915 of 781,033 contacts requests in the window. Its rate rose from 4,037/min at 22:40 IST to 31,837/min at 23:05 IST.",
      "confidence": "high"
    },
    {
      "finding": "OpenSearch search capacity exhausted predominantly on one node",
      "domain": "conversations-reporting-prod",
      "node": "pQlL2kbyRYyxGSWnKQoT7A",
      "evidence": {
        "cpu_peak_percent": 99.37,
        "cpu_peak_ist": "23:06",
        "search_queue_peak": 1003,
        "search_queue_peak_ist": "23:01",
        "new_search_rejections": 1085446,
        "rejection_interval_ist": "22:44–23:11",
        "comparison": "Another node added 335 rejections; the other 14 nodes' counters remained unchanged."
      },
      "corroboration": "Reporting ERROR logs at 22:56–22:58 contain PLATFORM_CORE_01_ESCLIENT_SEARCH_ERROR and search_phase_execution_exception. The contacts handler performs location-routed email-messages searches using the reporting Elasticsearch client.",
      "caveat": "The exact affected shard and initiating tenant were not established. SearchLatency did not peak with the incident, so that metric does not independently corroborate latency degradation.",
      "confidence": "high"
    },
    {
      "finding": "Absolute impact and secondary application memory pressure",
      "http_5xx_counter_increase": {
        "servers_usc1": 5723,
        "web_users_servers_usc1": 920,
        "total": 6643
      },
      "resources": {
        "cpu_limit_cores": 1.1,
        "maximum_observed_pod_cpu_cores": 0.895,
        "memory_limit_bytes": 1180696576,
        "maximum_observed_memory_limit_utilization_percent": 98.17,
        "memory_peak_ist": "23:01",
        "application_restarts": 13,
        "restart_interval_ist": "23:02–23:04",
        "termination_reason_metric": "OOMKilled",
        "maximum_observed_event_loop_p99_seconds": 0.131
      },
      "interpretation": "Application CPU saturation was not demonstrated. Memory pressure and OOM restarts were demonstrated by metrics, but occurred after search rejections began; they do not explain incident onset.",
      "caveat": "ClickHouse returned 919 HTTP 500 records, substantially below the metric count. Treat logs as incomplete coverage, not the total impact. Kubernetes/kubelet confirmation remains unavailable."
    },
    {
      "finding": "Recovery verified while resync continued",
      "evidence": "The affected node's queue reached zero and its rejection counter stopped increasing at 23:11 IST. Both clusters' one-minute 5xx increases were zero from 23:11 through 00:00 IST. Resync contacts traffic continued at 6,770/min at 23:15 and 6,437/min at 23:45.",
      "interpretation": "Recovery tracks reduced request intensity rather than completion of all resync work."
    },
    {
      "finding": "Retry amplification and initiating resync action remain unresolved",
      "evidence": "No worker log rows were returned for 22:55–23:00 IST. Worker traces confirmed activity but exposed Firestore/PubSub operations without reporting HTTP spans.",
      "limitations": "Request counters cannot distinguish original calls from retries. No verified worker retry policy, delivery-attempt distribution, shard mapping, or deployment/configuration trigger was obtained."
    }
  ],
  "recommended_actions": [
    "Apply a reporting-call concurrency/rate budget to the confirmed resync caller; determine the safe threshold through measurement rather than using the incident peak.",
    "Verify caller HTTP retries and Pub/Sub redelivery before attributing amplification or changing retry policy.",
    "Investigate reporting in-flight request buffering and OOM behavior during downstream rejection/queueing."
  ],
  "log_queries_used": [
    "SELECT substring(log,1,2200) AS msg FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-10 17:26:00' AND timestamp < '2026-12-10 17:28:00' AND deployment_name='conversations-reporting-api' AND log_level='error' LIMIT 5",
    "SELECT timestamp,log,json_payload FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-10 17:26:00' AND timestamp < '2026-12-10 17:28:00' AND deployment_name='conversations-reporting-api' AND log='PLATFORM_CORE_01_ESCLIENT_SEARCH_ERROR:' LIMIT 1",
    "SELECT toStartOfFiveMinutes(timestamp) AS t,countIf(log_level='error') AS errors,countIf(http_status>=500 AND http_status<600) AS http5xx,countIf(http_status>=200) AS responses,countIf(http_request_url LIKE '%/conversations-reporting/contacts%') AS contacts FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-10 17:00:00' AND timestamp < '2026-12-10 18:30:00' AND deployment_name='conversations-reporting-api' GROUP BY t ORDER BY t",
    "SELECT log_level,count() AS n,any(substring(log,1,800)) AS example FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-10 17:25:00' AND timestamp < '2026-12-10 17:30:00' AND (deployment_name='core-crm-contact-resync-worker' OR container_name='core-crm-contact-resync-worker') GROUP BY log_level"
  ],
  "key_metric_queries": [
    "sum by(sourceContainer)(increase(http_requests_total{container=\"conversations-reporting-api\",route=\"/conversations-reporting/contacts\"}[90m]))",
    "sum by(cluster)(increase(http_requests_total{container=\"conversations-reporting-api\",status=\"5XX\"}[90m]))",
    "sum(increase(kube_pod_container_status_restarts_total{container=\"conversations-reporting-api\"}[1m]))",
    "sum by(reason,cluster)(kube_pod_container_status_last_terminated_reason{container=\"conversations-reporting-api\"})"
  ],
  "sources": {
    "elasticsearch": "https://grafana.platform.prd.msgsndr.net/d/aws-es-high-cpu-node?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-reporting-prod&var-nodeId=pQlL2kbyRYyxGSWnKQoT7A&from=1796922000000&to=1796927400000",
    "reporting_requests": "https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-reporting-api&var-route=All&from=1796922000000&to=1796927400000",
    "log_explorer_urls": [],
    "access": "Validated existing Grafana session; ClickHouse production logs and Grafana metrics queried read-only. GCP Log Explorer is retired for these production logs."
  }
}

## Evidence

### Dashboards (incident window)
- [Contacts traffic — reporting API: 31,837 requests/minute at 23:05 IST](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-container=conversations-reporting-api&var-method=All&var-route=%2Fconversations-reporting%2Fcontacts&var-pod_name=All&from=1796922000000&to=1796925600000&viewPanel=1)
- [Slow email requests — reporting API: check the 30-second threshold](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-reporting-api&var-method=All&var-route=%2Fconversations-reporting%2Femails&var-pod_name=All&var-latencyThreshold=30&from=1796922000000&to=1796925600000&viewPanel=13)
- [Pod creation — reporting API: new pods around 23:00 IST](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-reporting-api&var-pod_name=All&var-gcpProject=highlevel-backend&from=1796922000000&to=1796925600000&viewPanel=52)

### Related incidents
- [Reporting alert thread documents resync attribution and recovery — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796929340466729?thread_ts=1796924263.459529)
- [Database alert records contacts-resync activity spike — 10 Dec](https://gohighlevel.slack.com/archives/C09JSAXKKG8/p1796924884870599)
- [Reporting deployment and QA confirmation earlier that day — 10 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796881522117789)

## Investigation Timeline

**Deep dive passes**: 1
**Worker calls**: 10

**Total worker time**: 857.7s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.2s | ✓ |
| grafana-worker | worker | 184.6s | ✓ |
| kubectl-worker | worker | 72.1s | ✓ |
| log-explorer-worker | worker | 115.7s | ✓ |
| slack-worker | worker | 89.2s | ✓ |
| triage | worker | 19.6s | ✓ |
| triage_llm_ranking | decision | 34.4s | ✓ |
| deep_dive_pass_1 | worker | 298.0s | ✓ |
| follow_up_check | decision | 14.6s | ✓ |
| cross_validation | worker | 26.3s | ✓ |

## Alert Context

```
||• Tonight’s burst of reporting alerts (10 Dec, 10:45 to 11:10 PM IST) was one incident, not eight separate ones. • A contacts resync for one sub-account sent contact lookups to the reporting service at about 30k a minute, roughly six times the usual peak, and the reporting search store started turning queries away. • Email reporting pages were slow or failed for about 15 minutes. Roughly 5% of requests failed and about 70% took over 30 seconds. • It recovered on its own by 11:10 PM and has been clean since. • Tonight’s burst of reporting alerts (10 Dec, 10:45 to 11:10 PM IST) was one incident, not eight separate ones. • A contacts resync for one sub-account sent contact lookups to the reporting service at about 30k a minute, roughly six times the usual peak, and the reporting search store started turning queries away. • Email reporting pages were slow or failed for about 15 minutes. Roughly 5% of requests failed and about 70% took over 30 seconds. • It recovered on its own by 11:10 PM and has been clean since.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-10T19:25:33.480Z*