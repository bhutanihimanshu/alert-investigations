# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-29-22efd8b4
**Workload**: conversations-elastic-indexing-throttled-worker
**Container**: conversations-elastic-indexing-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-29T11:35:17.319Z
**Status**: delivering

## Root Cause

**Summary**: Transient ingress exceeding processing throughput is plausible, but neither its initiating trigger nor its causal connection to the reported CPU warning is established. Confirm with aligned CPU and publish/ack metrics, incident warning contents, and publisher attribution before recommending capacity or code changes.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert reported CPU at 94.47% versus an 85% threshold at 17:05:17 IST. WARNING volume peaked at 3,818/min six minutes earlier, approximately 51 times the median of returned baseline bins. CPU utilization, warning contents and recovery remain unverified because access failed; warning volume alone does not establish causation.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The burst/backlog triage direction remains supported: ingress exceeded acknowledgements, then the queue drained. The initiating trigger remains unproven.

Need incident warning logs, publisher attribution by location/event source, CFS throttling metrics, live HPA configuration, and deployed CPU alert rules. Local source indicates CPU is measured against requests, not limits; contact-import linkage and throttling remain unverified.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring log histogram | WARNING volume peaked at 3,818/min at 16:59 IST, about 51 times the returned baseline median. Warning contents and their relationship to CPU remain unknown. | ✓ |
| Deep-dive synthesis | Reports earlier metrics showing ingress exceeding acknowledgements followed by queue drainage. Underlying time series are absent from the supplied evidence; this is not independent corroboration. | ✓ |
| Local application source | Supports multiple ingress paths and bypassed per-location rate limiting in the throttled lane. Establishes possible mechanisms, not the incident trigger; deployed revision is unverified. | ✓ |
| Slack | Confirms alert acknowledgement, but provides no diagnosis or recovery confirmation. Contact-import discussion concerns a different workload. | ✗ |
| Grafana and Kubernetes | Authentication and connectivity failures prevented independent verification of CPU, throttling, resources, HPA and pod health. | ✗ |

### Discrepancies
- No causal explanation meets the requirement for two independent supporting sources.
- The warning peak precedes the CPU alert by approximately six minutes; aligned CPU measurements are unavailable.
- CPU denominator is unverified in the deployed rule. Local source suggests requests, so 94.47% does not establish CPU-limit saturation.
- Falsification check: the reported delivery-to-ack ratio of 1.013 weakens dominant consumer-redelivery amplification, but does not exclude repeated new publishes.
- Warning semantics include acknowledged stale events; warning volume alone cannot establish processing failure.
- Contact-import causation, cross-channel correlation and recovery remain unverified. Missing error series and unavailable pod data do not establish health.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "conversations-elastic-indexing-throttled-worker",
  "alert_time_ist": "2026-12-29T17:05:17+05:30",
  "summary": "Ingress exceeding acknowledgement throughput remains supported by prior-pass metrics. This pass verified additional routing and warning semantics in local source; the initiating publisher, incident warning contents and CPU throttling remain unverified.",
  "confidence": {
    "processing_pressure": "medium",
    "initiating_trigger": "low"
  },
  "new_findings": [
    {
      "finding": "The throttled subscription bypasses the worker's per-location rate-limit check.",
      "implication": "The lane name does not establish CPU throttling or an enforced processing-rate ceiling.",
      "source": "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/workers/conversations-elastic-indexing-worker.ts:436",
      "scope": "Local source; deployed revision unverified."
    },
    {
      "finding": "The main worker routes two hard-coded high-event locations directly into this lane; other locations overflow after the configured per-location threshold, defaulting to 4,500 events per 60 seconds.",
      "implication": "Lane ingress need not represent a newly crossed threshold. Attribution must distinguish always-routed locations, threshold overflow and participant-triggered republishes.",
      "sources": [
        "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/workers/conversations-elastic-indexing-worker.ts:287",
        "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/workers/conversations-elastic-indexing-worker.ts:445",
        "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/src/events/elastic-upstream/participants-handler.ts:127"
      ],
      "incident_attribution": "Unverified."
    },
    {
      "finding": "Version-conflict warnings acknowledge stale events; lock-acquisition failures exclude affected conversations from the processing pass.",
      "implication": "Warning volume alone cannot distinguish successfully discarded stale updates from processing contention.",
      "sources": [
        "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/workers/conversations-elastic-indexing-worker.ts:1021",
        "/Users/himanshu.bhutani/Workspace/marketplace-backend/apps/conversations/workers/conversations-elastic-indexing-worker.ts:1168"
      ],
      "incident_warning_pattern": null
    }
  ],
  "cross_validation": {
    "historical_context": "SQLite confirms two November 19 investigations with similar one-replica processing pressure; both have rca_confirmed=0.",
    "counterevidence": "Prior-pass delivery-to-acknowledgement ratio of 1.013 argues against dominant consumer redelivery amplification, but does not exclude repeated new publishes.",
    "contact_import_causation": "Not established."
  },
  "access": {
    "path_used": "Existing Grafana CLI with automatic main-Chrome session reuse; read-only kubectl.",
    "grafana": "/api/org returned 401; automatic refresh could not read Chrome's cookie file.",
    "native_browser": "Unavailable.",
    "kubernetes": "HPA retrieval failed with timeout and connection reset against 10.110.64.2:443.",
    "delegation": "Subagent launch failed before execution."
  },
  "remaining_evidence": [
    "Incident WARNING patterns and location/event-source attribution from prod_logs.fluentLogsNewWorkersCluster.",
    "CFS throttled-period counters aligned with CPU usage and the backlog window.",
    "Live HPA configuration, deployed CPU alert rules and deployed application revision.",
    "Whether the prior-pass 21m27s indexing delay exceeded the lane's intended tolerance."
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "next_action": "Restore authenticated Grafana access, then correlate publisher attribution and warning patterns with publish/ack rates before recommending capacity or code changes."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-elastic-indexing-throttled-worker%22%0Aseverity%3DWARNING;timeRange=2026-12-29T11%3A24%3A00Z%2F2026-12-29T11%3A34%3A00Z?project=highlevel-backend)

### Related incidents
- [Upstream-sync worker production pipeline succeeded — 28 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798471161351309)
- [Different upstream-sync worker: contact-import bursts and reported recovery — 27 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798359421820929)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 959.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.7s | ✗ grafana: expired |
| grafana-worker | worker | 34.3s | ✓ |
| kubectl-worker | worker | 60.0s | ✓ |
| log-explorer-worker | worker | 84.8s | ✓ |
| slack-worker | worker | 114.1s | ✓ |
| triage | worker | 18.8s | ✓ |
| triage_llm_ranking | decision | 35.5s | ✓ |
| deep_dive_pass_1 | worker | 211.8s | ✓ |
| follow_up_check | decision | 13.4s | ✓ |
| deep_dive_pass_2 | worker | 130.5s | ✓ |
| follow_up_check | decision | 12.0s | ✓ |
| deep_dive_pass_3 | worker | 98.6s | ✓ |
| cross_validation | worker | 22.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I4MK65J2XJIVJ|#145671 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=11556302012937806477|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-indexing-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-indexing-throttled-worker Cluster: gke-workers-usc1-prd current_value: 94.47% *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I4MK65J2XJIVJ|#145671 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=11556302012937806477|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-indexing-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-indexing-throttled-worker Cluster: gke-workers-usc1-prd current_value: 94.47%
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-29T11:51:55.929Z*