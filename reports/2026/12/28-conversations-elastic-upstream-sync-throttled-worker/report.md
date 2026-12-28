# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-28-6061bf46
**Workload**: conversations-elastic-upstream-sync-throttled-worker
**Container**: conversations-elastic-upstream-sync-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-28T14:43:09.245Z
**Status**: delivering

## Root Cause

**Summary**: Elevated processing demand coincided with CPU pressure on the throttled upstream-sync worker, and independent queue metrics confirm substantial processing delay. Concurrent contact imports are the leading trigger, supported by matching timing and location, but the full imports-to-mutations-to-overflow chain remains unproven. CPU-specific capacity limitation and the deployed scaling ceiling are also unconfirmed. As of 20:32 IST, backlog was draining but recovery was incomplete. Verify mutation linkage and deployed limits before tuning capacity or concurrency.
**Confidence**: medium
**Category**: processing_capacity_pressure_with_suspected_import_trigger

## Triage

**Primary Anomaly**: cpu_high
**Details**: CPU reached 108.11% of requests with 90.7% of scheduling periods throttled, alongside processing throughput of 1,018 messages/s—6.6 times the seven-day mean. CPU remains within historical peaks; memory is normal and Grafana reports no restarts in the last hour. Candidate inv-2026-12-27-c0a43c43 matches the workload and recurring capacity-pressure pattern, but current backlog, import attribution and recovery are unverified. Deleted-contact warnings peaked approximately seven minutes before the alert and do not establish causation. Partial metrics and unavailable Kubernetes access limit confidence.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: CONTACT arrivals exceeded processing capacity at the five-replica ceiling. Leading overflow locations are identified, but the originating producer/import action remains unconfirmed.

More data needed:

- Import job IDs, batch volumes and contact mutations for the leading locations before 20:10 IST.
- Deployed runtime flow-control settings and image-matched source to assess concurrency constraints.
- Fresh backlog and oldest-message age to establish recovery.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | CPU reached 108.11% of requests with 90.7% of scheduling periods throttled as processing reached 1,018 messages/s, 6.6 times the weekly mean. Five pods were observed; memory was normal and no restarts were recorded. | ✓ |
| Cloud Monitoring | Backlog declined from 467,523 to 421,971 messages at 20:30–20:32 IST, while oldest-message age reached 549 seconds at 20:31. This independently confirms queued processing demand and incomplete recovery, but does not isolate CPU as the bottleneck. | ✓ |
| Import-worker logs | Three import jobs started 631 distinct batches before the reported 20:10 IST CONTACT overflow peak at a location previously attributed 38.1% of overflow records. Timing and location support an import trigger; successful mutations and contact-level linkage remain unverified. | ✓ |
| Slack context | Prior incidents support a recurring import/capacity-pressure pattern. The current thread provides no independent diagnosis or recovery confirmation. | ✓ |
| Worker logs | Deleted-contact warnings peaked approximately seven minutes before the alert and do not explain CPU pressure. No ERROR/fatal patterns appeared in the examined window; this does not exclude unlogged processing constraints. | ✓ |

### Discrepancies
- The alert reported 114.2% CPU; a later metric sample showed 108.11%. The alert expression was not retrieved, and Grafana responses were partial.
- CPU and throttling remained within historical peaks. High CPU alone therefore does not establish a new defect or the sole throughput bottleneck.
- Five running pods were observed, but the deployed five-replica ceiling and flow-control settings were not verified; Kubernetes access and image inspection failed.
- Import batch starts do not prove successful contact mutations or unique event volume. Mutation-to-overflow linkage is the missing causal check.
- Recovery measurements were taken after the alert. They establish residual backlog, not arrival-versus-processing rates at alert onset. Grafana exporter values lagged direct Cloud Monitoring.
- Cross-service infrastructure correlation was not checked; the supplied false flag does not establish absence of an infrastructure event.

## Deep Dive Findings

{
  "workload": "conversations-elastic-upstream-sync-throttled-worker",
  "pass": 3,
  "conclusion": "Three import jobs were active for the largest overflow location before 20:10 IST, strengthening import-driven demand as the trigger. Exact contact-mutation linkage remains unproven. The backlog is draining but has not recovered.",
  "findings": {
    "import_attribution": {
      "location_id": "Lf0jp5PB4DTI0reyI9ks",
      "date": "2026-12-28",
      "jobs": [
        {
          "import_request_id": "6b32737c783b156d16b57821",
          "bulk_request_id": "QC3pZo8DwyNBmHvybMNp",
          "first_batch_start_ist": "20:04:53",
          "distinct_batches_started_before_20_10": 355
        },
        {
          "import_request_id": "6b3273ae319a319b8dcc7e19",
          "bulk_request_id": "ESmBEx1sQUFY9xEQYl7D",
          "first_batch_start_ist": "20:06:39",
          "distinct_batches_started_before_20_10": 201
        },
        {
          "import_request_id": "6b32741a41df0f0d1f951d61",
          "bulk_request_id": "4OroC5KEZU9ww7ROmW78",
          "first_batch_start_ist": "20:08:09",
          "distinct_batches_started_before_20_10": 75
        }
      ],
      "total_batch_starts": 631,
      "verification": "Server-side aggregation identified three jobs; a separate five-row query confirmed the first job's initial batch records.",
      "correlation": "These starts precede the supplied 20:10 CONTACT overflow peak. Previous-pass Elasticsearch evidence attributed 38.1% of incident-window overflow records to this location.",
      "correction": "Location and import IDs are in json_payload fields, not necessarily log text. Earlier text-only searches missed these records.",
      "limitations": "Batch starts do not establish batch size, successful mutations, unique contact counts or a contact-ID join to overflow. No matching batch-start records were returned for 8f6SD0DNJY3JFNOepEBo during 19:30–20:10 IST. Completion-count queries returned no matching records."
    },
    "recovery": {
      "source": "Direct Cloud Monitoring API",
      "subscription": "conversations-elastic-upstream-throttled-events-sub",
      "backlog": [
        {"time_ist": "2026-12-28 20:30", "messages": 467523},
        {"time_ist": "2026-12-28 20:31", "messages": 458230},
        {"time_ist": "2026-12-28 20:32", "messages": 421971}
      ],
      "oldest_unacked_age": {
        "time_ist": "2026-12-28 20:31",
        "seconds": 549
      },
      "assessment": "Queue depth is declining, but substantial backlog and increasing oldest-message age preclude declaring recovery.",
      "caveat": "Grafana's exporter showed older values than direct Cloud Monitoring; direct timestamped points are used here."
    },
    "runtime_constraints": {
      "verified": "Grafana returned five pods using image_spec digest sha256:7606483da3f3d7626f2d0197737a1789409bfe28cd823357c2de708f802975b4.",
      "local_source": {
        "checkout": "/Users/himanshu.bhutani/Workspace/mb-himanshu-date-updated",
        "commit": "887da4d08acba97264c317f2aea54c428566ed22",
        "throttled_lane_flow_control": 80,
        "ack_deadline_seconds": 120,
        "max_replicas": 5,
        "behavior": "Main lane republishes over-limit location events; throttled lane bypasses that rate-limit check and processes them."
      },
      "status": "Runtime environment and image-matched source remain unverified. Artifact image inspection failed with USER_PROJECT_DENIED. Local configuration does not prove deployed concurrency or that concurrency is the limiting resource."
    }
  },
  "confidence": {
    "capacity_shortfall": "High based on supplied CPU/throughput evidence and fresh backlog measurements.",
    "import_activity_for_leading_location": "High.",
    "imports_caused_CONTACT_overflow": "Medium; timing and location align, but mutation-level linkage is missing."
  },
  "log_queries_used": [
    {
      "purpose": "Attribute pre-alert batch starts",
      "sql": "SELECT json_payload['locationId'] location, json_payload['importRequestId'] import_id, json_payload['bulkRequestId'] bulk_id, count() batch_start_records, uniqExact(json_payload['batchId']) distinct_batch_numbers, min(timestamp) first_seen, max(timestamp) last_seen FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-28 14:00:00' AND timestamp < '2026-12-28 14:40:00' AND container_name='crm-contacts-bulk-action-import-batch-worker' AND position(log,'Start processing batch')>0 AND json_payload['locationId'] IN ('Lf0jp5PB4DTI0reyI9ks','8f6SD0DNJY3JFNOepEBo') GROUP BY location,import_id,bulk_id ORDER BY batch_start_records DESC LIMIT 10"
    },
    {
      "purpose": "Find completed mutation counts; returned no rows",
      "sql": "SELECT json_payload['importRequestId'] import_id, count() completion_records, sum(toInt64OrZero(json_payload['successCount'])) successful_records FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-28 14:30:00' AND timestamp < '2026-12-28 14:40:00' AND container_name='crm-contacts-bulk-action-import-batch-worker' AND log='Update success and error count' AND json_payload['locationId'] IN ('Lf0jp5PB4DTI0reyI9ks','8f6SD0DNJY3JFNOepEBo') GROUP BY import_id"
    }
  ],
  "source_urls": {
    "logs": "https://grafana.platform.prd.msgsndr.net/explore?orgId=1&left=%7B%22datasource%22%3A%22afure1n2cc3cwd%22%2C%22range%22%3A%7B%22from%22%3A%222026-12-28T14%3A00%3A00Z%22%2C%22to%22%3A%222026-12-28T14%3A40%3A00Z%22%7D%7D",
    "subscription": "https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-throttled-events-sub?project=highlevel-backend",
    "url_limitations": "Log Explorer link is time-scoped, not query-prefilled or visually verified."
  },
  "recommended_next_steps": [
    "Retrieve batch documents and contact audit records for the three import IDs to establish row volumes and mutation linkage.",
    "Continue timestamped backlog and oldest-age checks until both return to baseline.",
    "Verify deployed environment and image provenance before changing concurrency or capacity; preserve the throttled lane's Elasticsearch protection."
  ],
  "access": "Validated saved-session Grafana CLI and gcloud-authenticated Cloud Monitoring. Delegation failed because the executor could not load the child thread. No production changes or messages were made."
}

## Evidence

### Dashboards (incident window)
- [CPU — conversations-elastic-upstream-sync-throttled-worker exceeds requests](https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-subTeam=conversations&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798467189245&to=1798470789245&viewPanel=16)
- [Memory — conversations-elastic-upstream-sync-throttled-worker below requests](https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-subTeam=conversations&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798467189245&to=1798470789245&viewPanel=40)
- [Message volume — conversations-elastic-upstream-sync-throttled-worker surge near 20:10 IST](https://grafana.platform.prd.msgsndr.net/d/f8c0807d-8d1f-4619-a0fb-376d5579abb5?orgId=1&var-prom_datasource=ber8nnhvgsjy8f&var-subscription=conversations-elastic-upstream-throttled-events-sub&var-app=conversations-elastic-upstream-sync-throttled-worker&var-pod=.*&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&from=1798467189245&to=1798470789245&viewPanel=1)

### Related incidents
- [Related upstream-sync production pipeline succeeded — 28 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798441288252879)
- [CPU increase reported live, followed by recurrence — 24 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798129132402089)
- [Earlier CPU burst reportedly recovered — 28 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798408734331749)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1458.3s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.2s | ✓ |
| grafana-worker | worker | 189.4s | ✓ |
| kubectl-worker | worker | 89.7s | ✓ |
| log-explorer-worker | worker | 129.7s | ✓ |
| slack-worker | worker | 116.3s | ✓ |
| triage | worker | 16.0s | ✓ |
| triage_llm_ranking | decision | 36.6s | ✓ |
| deep_dive_pass_1 | worker | 253.7s | ✓ |
| follow_up_check | decision | 13.8s | ✓ |
| deep_dive_pass_2 | worker | 299.7s | ✓ |
| follow_up_check | decision | 12.0s | ✓ |
| deep_dive_pass_3 | worker | 271.9s | ✓ |
| cross_validation | worker | 26.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5KZ9EZK3B6BD|#145579 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-upstream-sync-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 114.2% :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5KZ9EZK3B6BD|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5KZ9EZK3B6BD|#145579 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-upstream-sync-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 114.2% :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5KZ9EZK3B6BD|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-28T15:05:15.149Z*