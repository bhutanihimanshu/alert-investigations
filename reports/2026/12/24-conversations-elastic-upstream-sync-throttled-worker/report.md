# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-24-3a0a3c47
**Workload**: conversations-elastic-upstream-sync-throttled-worker
**Container**: conversations-elastic-upstream-sync-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-24T16:18:52.402Z
**Status**: delivering

## Root Cause

**Summary**: A throughput burst coincided with elevated CPU usage, and warnings recurred after the reported CPU-request increase. Concurrent large contact imports are a plausible initiating trigger, but their contribution to diverted worker traffic is not proven. Five-pod saturation, node slowness and sustained recovery are unverified. Retrieve tenant-scoped request and CONTACT audit records to establish attribution, and reconcile the CPU alert calculation before selecting a capacity or alert-threshold change.
**Confidence**: medium
**Category**: load_related_cpu_pressure_trigger_unconfirmed

## Triage

**Primary Anomaly**: cpu_high
**Details**: CPU warnings recurred after the reported request increase from 250m to 500m. At 00:00 IST, CPU peaked at 2.557 cores alongside throughput of 774.46 messages/s, both above observed baseline maxima. Latest sampled utilization declined below threshold, but sustained recovery is unverified. Historical candidates provide no direct RCA match; candidate 9 offers only a load-versus-request-threshold analogy. Logs and pod health were unavailable.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: concurrent contact imports likely drove CONTACT bursts that saturated the five-pod throttled lane; retry amplification is not supported.

To confirm the initiating root cause, inspect the identified bulk requests for actor/scheduler, import size and changed fields, and obtain contact/event-level linkage between imports and diverted traffic. Current location-and-time correlation strongly implicates imports but does not prove attribution.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | CPU and throughput peaked together at 00:00 IST: 2.557 cores and 774.46 messages/s, exceeding observed baseline maxima. Supports load-related CPU pressure, but does not identify imports as the source or establish capacity saturation. | ✓ |
| Import file and batch logs | Seven imports contained 807,876 input rows. All 1,612 matched batch records reported deliveryAttempt=1 and success=true, although some rows failed. Confirms concurrent import activity; contact-level linkage to throttled-worker traffic remains unproven. File and batch records corroborate job sizes, not independent causal attribution. | ✓ |
| Slack context | Reported CPU-request increase from 250m to 500m and initial improvement were followed by another warning at 23:57 IST, close to the midnight metric peak. Supports recurrence after mitigation; node-performance attribution remains unverified. | ✓ |
| Source-code inspection | Import updates can emit CONTACT audit records linking contacts to bulk requests. This establishes a plausible mechanism, but matching incident records and the deployed revision were not verified. | ✓ |
| Kubernetes and workload logs | Unavailable. Cannot independently confirm throttling, restarts, limits, HPA constraints, processing failures or downstream retries. This is an evidence gap, not contradictory evidence. | ✗ |

### Discrepancies
- Medium confidence applies to load-related CPU pressure; the initiating import attribution remains low confidence. No two independent sources establish the complete import-to-diversion-to-CPU causal chain.
- The original warning occurred at 21:48 IST; the strongest quantified CPU/throughput correlation concerns the later midnight recurrence. The supplied log-analysis window excludes that recurrence.
- Current CPU of 1.002 cores against 2.5 requested cores implies approximately 40.1%, whereas the separate recording rule reports 16.7%. Different windows or aggregation may explain this; the alert calculation was not reproduced.
- The rollout followed the original warning, weakening a rollout-trigger hypothesis for initial onset. Jenkins success alone does not prove throttled-worker rollout health.
- Falsification checks remain incomplete: compare import-linked CONTACT events and diverted traffic against CPU timing and non-import baselines. First-attempt import batches weaken batch-redelivery amplification, but do not exclude downstream retries. Missing telemetry does not establish healthy pods or absence of errors.

## Deep Dive Findings

{
  "workload": "conversations-elastic-upstream-sync-throttled-worker",
  "alert_type": "CPUUsageAboveWarning",
  "confidence": "medium",
  "summary": "Concurrent contact imports remain the leading trigger. This pass verified seven imports totaling 807,876 input rows, but could not establish the initiating actor, scheduler, actual changed fields, or contact-level attribution to diverted events.",
  "findings": {
    "verified_import_sizes": {
      "fcmGnWSxJBJXDmypjieo": 90000,
      "A0DczpvgMcsZ0QpwZUr1": 77085,
      "vZlicraHwmsqWDV3qLGF": 128166,
      "EgiFF1kaV9hfcosHuYau": 128166,
      "qugQUzfnWPXlETrpEW6d": 128166,
      "1YFnTMVaD2h9uPqCkslm": 128166,
      "7FwOG8JRzPmkBEEpzoeZ": 128127
    },
    "size_validation": "File-worker records and batch-worker records agree on each job's total. Source confirms total represents importRequest.totalRecords, repeated per batch; these totals must not be summed across batches. Input rows are not unique contacts or diverted-event counts.",
    "actor_and_scheduler": {
      "actor": null,
      "scheduler": null,
      "evidence": "None of 1,612 matched batch records contained userId. The seven file-worker records also omitted it. Successful-path source omits this field.",
      "qualification": "Four concurrent jobs had identical row counts. This does not prove a common actor, file, or scheduler."
    },
    "retry_and_error_check": {
      "batch_records": 1612,
      "delivery_attempt": "All recorded deliveryAttempt=1.",
      "batch_success": "All recorded success=true.",
      "row_errors": {
        "fcmGnWSxJBJXDmypjieo": 76,
        "A0DczpvgMcsZ0QpwZUr1": 77,
        "other_five_jobs": 0
      },
      "assessment": "Import-batch redelivery amplification remains unsupported. Batch success does not imply every input row succeeded; downstream retries were not independently checked."
    },
    "contact_linkage": {
      "status": "unproven",
      "evidence": "Live throttle-index mapping and inspected producer code contain location/model/lane metadata but no contact ID or bulk-request ID.",
      "available_source_contract": "Import updates emit CONTACT audit records with contact ID, source=bulk-import, sourceId=bulkRequestId, sourceName and changedFields derived from the actual diff. Bulk-action logs retain documentIdentifierId for contact linkage.",
      "access_gap": "The queried production-log and CRM Frontend ClickHouse datasources exposed no application-audit or bulk-action tables. No matching audit records were retrieved.",
      "source_qualification": "Local source identifies the evidence contracts; its exact deployment revision during the incident was not verified."
    },
    "corrections_to_previous_pass": [
      "A0DczpvgMcsZ0QpwZUr1 first recorded batch completion was 21:48:39.708 IST, approximately 13 seconds before the 21:48:52.402 warning. The previous claim that it followed the alert was incorrect; onset attribution remains uncertain.",
      "Extending the observation window found midnight import batches continuing through 00:09:59 IST. The earlier 00:03 cutoff did not establish job completion."
    ]
  },
  "log_queries_used": [
    {
      "datasource_uid": "e97f1d17-b94c-407a-b1d8-014e6b31b217",
      "index": "crm-contacts-bulk-action-import-batch-events-sub-mon60d-2026-12-21",
      "utc_window_half_open": [
        "2026-12-24T16:08:00Z",
        "2026-12-24T18:40:00Z"
      ],
      "filter": "bulkRequestId.keyword in the seven verified_import_sizes keys",
      "aggregations": "Group by bulkRequestId; total min/max, importRequestId, userId presence, deliveryAttempt, success, errorCount sum and first/last timestamp.",
      "validation": "Repeated aggregation returned 1,612 records, identical job totals and zero failed shards."
    },
    {
      "datasource_uid": "e97f1d17-b94c-407a-b1d8-014e6b31b217",
      "index": "crm-contacts-bulk-action-import-file-events-sub-mon60d-2026-12-21",
      "utc_window_half_open": [
        "2026-12-24T16:00:00Z",
        "2026-12-24T18:40:00Z"
      ],
      "filter": "bulkRequestId.keyword in the seven verified_import_sizes keys",
      "projection": [
        "bulkRequestId",
        "importRequestId",
        "total",
        "userId",
        "timestamp",
        "success",
        "locationId"
      ],
      "result": "Seven records; totals agree with batch records; userId absent."
    },
    {
      "datasources": [
        "ClickHouse Prod Logs",
        "Clickhouse CRM Frontend"
      ],
      "sql": "SELECT database,name FROM system.tables WHERE name ILIKE '%audit%' OR name ILIKE '%bulk%' LIMIT 40",
      "result": "Prod Logs exposed only gcp_audit_logs; CRM Frontend returned no matching tables."
    },
    {
      "sql": "SELECT deployment_name,count() n FROM prod_logs.fluentLogsWorkersCluster WHERE timestamp >= '2026-12-24 18:23:00' AND timestamp < '2026-12-24 18:24:00' AND deployment_name LIKE '%import%' GROUP BY deployment_name ORDER BY n DESC LIMIT 20",
      "result": "Zero rows; this does not establish absence of import activity."
    }
  ],
  "sources": {
    "log_explorer_url": "https://grafana.platform.prd.msgsndr.net/explore",
    "explorer_instructions": "Select ES - Search Monitoring Production and use the explicit indices, filters and UTC windows above; the default index is unrelated.",
    "throttle_mapping": "https://grafana.platform.prd.msgsndr.net/api/datasources/proxy/uid/e97f1d17-b94c-407a-b1d8-014e6b31b217/crm-conversations-es-monitoring-by-location-mon60d-2026-12-21/_mapping",
    "import_audit_source": "https://github.com/GoHighLevel/marketplace-backend/blob/5c038e5c0e7395b11222bcf019246b16391c286c/apps/bulk-actions/workers/crm-contacts-bulk-action-import-batch-worker.ts#L4217"
  },
  "remaining_evidence_needed": [
    "Tenant-scoped BulkRequestsV2 records: byUserId, createdBy, scheduleType and creation time.",
    "ImportRequest records: keyMap, tags, conflictResolution and importSource.",
    "CONTACT audit records filtered by location and sourceId=bulkRequestId, then contact/event identifiers linking those changes to upstream processing."
  ],
  "recommended_action": "Keep import-driven load as the working hypothesis, not a confirmed initiating RCA. Retrieve the tenant-scoped audit and request records before attributing the bursts to a specific actor or scheduler.",
  "limitations": "CPU, capacity and diversion correlations are inherited from supplied findings; sustained recovery was not rechecked. Sub-agent startup failed. No production changes, messages, reports or additional orchestrator investigations were created."
}

## Evidence

### Dashboards (incident window)
- [CPU — conversations-elastic-upstream-sync-throttled-worker: midnight spike and decline](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798127678000&to=1798138478000&viewPanel=16)
- [Memory — conversations-elastic-upstream-sync-throttled-worker: usage during CPU spike](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798127678000&to=1798138478000&viewPanel=30)

### Related incidents
- [Same worker also triggered critical CPU alert — 24 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798129430886999)
- [CPU warning recurred after reported mitigation — 24 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798136873411659)
- [Production upstream-sync worker pipeline succeeded — 24 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798131143637439)
- [Earlier production upstream-sync worker pipeline — 23 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798004697882999)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1512.6s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 7.2s | ✓ |
| grafana-worker | worker | 199.3s | ✓ |
| kubectl-worker | worker | 86.9s | ✓ |
| log-explorer-worker | worker | 65.8s | ✓ |
| slack-worker | worker | 117.4s | ✓ |
| triage | worker | 14.7s | ✓ |
| triage_llm_ranking | decision | 31.2s | ✓ |
| deep_dive_pass_1 | worker | 365.1s | ✓ |
| follow_up_check | decision | 15.0s | ✓ |
| deep_dive_pass_2 | worker | 320.3s | ✓ |
| follow_up_check | decision | 11.4s | ✓ |
| deep_dive_pass_3 | worker | 254.2s | ✓ |
| cross_validation | worker | 24.2s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9IHDU2G663WW|#144346 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&viewPanel=16&var-team=crm&var-cluster=gke-workers-usc1-prd&var-subTeam=conversations&var-container=conversations-elastic-upstream-sync-throttled-worker&from=now-180m&to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 109.8% :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9IHDU2G663WW|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9IHDU2G663WW|#144346 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-upstream-sync-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 109.8% :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I9IHDU2G663WW|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-24T19:13:51.012Z*