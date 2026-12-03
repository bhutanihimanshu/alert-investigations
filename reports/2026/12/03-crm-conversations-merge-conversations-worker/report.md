# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-03-318316bd
**Workload**: crm-conversations-merge-conversations-worker
**Container**: crm-conversations-merge-conversations-worker
**Cluster**: workers-us-central-production-cluster
**Channel**: slack
**Detected**: 2026-12-03T18:03:13.737Z
**Status**: delivering

## Root Cause

**Summary**: Elevated memory and absence of restarts are supported, but no allocation mechanism has two independent supporting sources. Transient allocation pressure during overlapping merge handlers remains a hypothesis; a leak, recovery, and deployment causation are unproven.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: memory_high
**Details**: Memory rose from 375.28 to 464.21 MiB at 23:27 IST and peaked at 471.2 MiB. The latest Grafana sample was 91.45% of request but 83.16% of limit. CPU increased without a comparable message-rate spike; Grafana and kubectl report zero restarts. The exact-workload historical candidate also had an unconfirmed cause, so it provides no RCA shortcut. Log entries were inaccessible; the later 346 MiB kubectl snapshot lacks a timestamp sufficient to establish recovery.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct: overlapping large merge handlers are the leading hypothesis, but the allocation mechanism is unconfirmed; a leak is not established.

Need recurrence-aligned page/document bytes, actual active-handler counts, heap/RSS/GC metrics and allocation/retention profiles. Also verify deployed image-to-source provenance, rendered Helm values and the loaded alert rule to resolve configuration discrepancies.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | Memory jumped at 23:27 IST and peaked at 471.2 MiB. CPU increased without a comparable message-rate increase; zero restarts. Recurrence GC activity supports transient allocations but does not identify their source. | ✓ |
| Kubernetes | Independently confirms zero restarts and live memory request/limit of 512/563 MiB. The untimed 346 MiB snapshot cannot establish recovery. | ✓ |
| Cloud Monitoring and pod logs | Warnings clustered near detection, but Cloud Logging access was denied. Retrieved pod logs lack page-byte and active-handler measurements, so overlapping merges are not causally confirmed. | ✗ |
| Slack | Repeats the memory warning without human diagnosis or resolution; this is not independent confirmation of the allocation mechanism. | ✗ |

### Discrepancies
- The reported 91% usage is relative to request; the latest initial-window sample was 83.16% of limit. The loaded alert expression remains unverified.
- Deployment-declared source specifies 1024 MiB/1 CPU limits, while live limits are 563 MiB/550m. Rendered Helm values and image-build provenance remain unverified.
- No ERROR series does not establish zero errors. Cross-container impact and identity skew were not checked despite false-valued output fields.
- Falsification remains incomplete: recurrence-aligned handler counts and allocation profiles must show whether memory rises during overlapping merges or independently of them. Stable sampled heap weakens a sustained heap-growth hypothesis but does not exclude a leak.

## Deep Dive Findings

{
  "workload": "crm-conversations-merge-conversations-worker",
  "alert_type": "PodMemoryUsageWarning",
  "assessment": {
    "root_cause": null,
    "leading_hypothesis": "Transient allocation pressure during overlapping merge handlers.",
    "confidence": "Low for the allocation mechanism.",
    "leak_established": false
  },
  "new_findings": [
    {
      "finding": "GC activity increased during the recurrence, without sustained growth in sampled heap usage.",
      "evidence": "At one-minute samples from 23:39–23:47 IST, heap usage ranged approximately 270–300 MiB and process RSS 388–478 MiB. At 23:42 IST, major GC consumed approximately 0.0029 seconds/second and minor GC 0.0046 seconds/second, measured over two-minute windows.",
      "interpretation": "Consistent with transient allocations and collection; neither identifies allocating objects nor proves that merge handlers caused the pressure. Different scrape timings prevent exact RSS/working-set alignment."
    },
    {
      "finding": "Deployment metadata provides a source revision candidate.",
      "evidence": "The live Deployment labels COMMIT_ID=6f0953c144bd790d38736551a91c3ee0601e7f9a and deployed_from_pr=37499 alongside the previously identified image digest. Worker and helper files at that revision match the local files.",
      "qualification": "This establishes deployment-declared provenance, not independently verified image-build provenance."
    },
    {
      "finding": "The resource discrepancy also exists against the deployment-declared revision.",
      "evidence": "That revision specifies 1024 MiB memory and 1 CPU limits; the live Deployment specifies 563 MiB and 550m. Requests match at 512 MiB and 500m.",
      "qualification": "Helm values retrieval again failed because secrets-list permission was denied. The transformation or override responsible remains unknown."
    },
    {
      "finding": "The recurrence reached pending alert state.",
      "evidence": "The ALERTS series reports PodMemoryUsageWarning pending at 23:42 IST, in alertgroup crm_common_pod-memory-usage.",
      "qualification": "This confirms evaluator state, not its loaded expression or duration."
    }
  ],
  "measurement_gaps": {
    "active_handlers": "No explicit merge-handler concurrency gauge appeared in the scoped metric inventory. Node active handles and requests are not handler counts.",
    "document_bytes": "Retrieved pod logs expose pages and moved counts, but no document/page byte measurements.",
    "allocation_profiles": "No allocation or retention profile was obtained; profiling was not activated.",
    "loaded_rule": "Still unverified; prior rules-API and platform-cluster access failures remain unresolved."
  },
  "next_action": "Obtain recurrence-aligned page-byte and active-handler measurements plus an allocation profile through an approved diagnostic workflow. Retrieve rendered Helm values and the evaluator's loaded rule before recommending configuration changes.",
  "log_queries_used": [
    "kubectl --request-timeout=20s --context gke_highlevel-backend_us-central1_workers-us-central-production-cluster -n default logs crm-conversations-merge-conversations-worker-779f7cd855-9j9fr -c crm-conversations-merge-conversations-worker --since-time=2026-12-03T18:10:00Z --timestamps --tail=60"
  ],
  "log_explorer_urls": [],
  "sources": [
    {
      "name": "Recurrence memory dashboard",
      "url": "https://prod.grafana.leadconnectorhq.com/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=workers-us-central-production-cluster&var-container=crm-conversations-merge-conversations-worker&var-pod_name=All&from=1796321340000&to=1796321820000&viewPanel=30"
    }
  ],
  "access": "Validated saved Grafana session, read-only kubectl and local Git history. Delegation failed to initialize. No production changes, messages or additional orchestrator investigation."
}

## Evidence

### Dashboards (incident window)
- [Memory — crm-conversations-merge-conversations-worker: jump at 23:27 IST](https://prod.grafana.leadconnectorhq.com/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=workers-us-central-production-cluster&var-container=crm-conversations-merge-conversations-worker&var-pod_name=All&var-gcpProject=highlevel-backend&from=1796319193000&to=1796322793000&viewPanel=30)
- [CPU — crm-conversations-merge-conversations-worker: rise alongside memory](https://prod.grafana.leadconnectorhq.com/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=workers-us-central-production-cluster&var-container=crm-conversations-merge-conversations-worker&var-pod_name=All&var-gcpProject=highlevel-backend&from=1796319193000&to=1796322793000&viewPanel=16)
- [Recurrence memory dashboard](https://prod.grafana.leadconnectorhq.com/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=workers-us-central-production-cluster&var-container=crm-conversations-merge-conversations-worker&var-pod_name=All&from=1796321340000&to=1796321820000&viewPanel=30)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22crm-conversations-merge-conversations-worker%22%0Aresource.labels.cluster_name%3D%22workers-us-central-production-cluster%22%0Aseverity%3DWARNING;timeRange=2026-12-03T17%3A53%3A13Z%2F2026-12-03T18%3A03%3A13Z?project=highlevel-backend)

### Related incidents
- [Conversations workers deployment mentioned before memory alert — 3 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796283900486509?thread_ts=1796280964.521639)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1251.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 7.6s | ✓ |
| grafana-worker | worker | 135.4s | ✓ |
| kubectl-worker | worker | 224.0s | ✓ |
| log-explorer-worker | worker | 176.0s | ✓ |
| slack-worker | worker | 88.1s | ✓ |
| triage | worker | 17.0s | ✓ |
| triage_llm_ranking | decision | 39.4s | ✓ |
| deep_dive_pass_1 | worker | 211.9s | ✓ |
| follow_up_check | decision | 14.1s | ✓ |
| deep_dive_pass_2 | worker | 163.8s | ✓ |
| follow_up_check | decision | 18.9s | ✓ |
| deep_dive_pass_3 | worker | 133.8s | ✓ |
| cross_validation | worker | 21.5s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I3JG1EDFWH6RL|#141638 PodMemoryUsageWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=15733886712733289648&amp;alert_id=12026186840929978403|source>*) summary: Workload Memory Usage Above Warning Threshold dashboard: <https://prod.grafana.leadconnectorhq.com/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=40&amp;var-team=crm&amp;var-cluster=workers-us-central-production-cluster&amp;var-subTeam=conversations&amp;var-container=crm-conversations-merge-conversations-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: crm-conversations-merge-conversations-worker, Cluster: workers-us-central-production-cluster current_value: 91.28% *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I3JG1EDFWH6RL|#141638 PodMemoryUsageWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=15733886712733289648&amp;alert_id=12026186840929978403|source>*) summary: Workload Memory Usage Above Warning Threshold dashboard: <https://prod.grafana.leadconnectorhq.com/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=40&amp;var-team=crm&amp;var-cluster=workers-us-central-production-cluster&amp;var-subTeam=conversations&amp;var-container=crm-conversations-merge-conversations-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: crm-conversations-merge-conversations-worker, Cluster: workers-us-central-production-cluster current_value: 91.28%
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-03T18:18:51.309Z*