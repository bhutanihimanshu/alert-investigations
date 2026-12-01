# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-01-9de0e262
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: web-users-servers-usc1-prd-cluster
**Channel**: slack
**Detected**: 2026-11-30T18:54:16.115Z
**Status**: delivering

## Root Cause

**Summary**: Suspected publisher delays propagated into redirect latency because redirect handling awaited side effects. Code confirms dependency usage and the blocking mechanism; Slack reports matching symptoms and restart recovery. Incident traces, deployed-source matching and route metrics are missing, so neither the trigger nor its contribution to the reported 94-second latency is established.
**Confidence**: low
**Category**: suspected_synchronous_dependency_blocking

## Triage

**Primary Anomaly**: none
**Details**: Reported links-api GET /links/r/2/:link_data latency was 94s versus a 30s threshold. Slack attributes redirect delays to a stuck Pub/Sub publisher on one of nine pods and reports recovery after restart; independent latency and publisher-error verification is unavailable. Current healthy replacement pods cannot establish incident-time health. No historical candidate matches this mechanism; CRM-conversations is an integration label that produced misleading retrieval matches.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct: awaited publishing can block redirects, but why the publisher became stuck is unproven.

Need incident-window affected-pod publisher logs, peer-pod comparisons, request traces linking redirect delays to publishing, and route histogram buckets/counts plus the alert expression to verify impact.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Reports publisher timeouts on one of nine pods, delayed redirects and recovery after restart. Underlying traces were not independently retrieved. | ✓ |
| Local source code | Redirect handling awaits publishing side effects, supporting a blocking mechanism. Source revision was not matched to the incident image. | ✓ |
| Kubernetes | Confirms replacement pods and unchanged image digest during mitigation; does not establish incident-time health or latency recovery. | ✗ |
| Cloud Monitoring | Verified a small ERROR peak, but inaccessible log contents prevent attribution to publishing or redirect latency. | ✗ |
| Grafana | Authentication failed; reported 94-second latency, request counts and recovery remain independently unverified. | ✗ |

### Discrepancies
- Slack and source code support a plausible mechanism, but two independent sources do not verify the incident causal chain.
- Successful publishes on the affected pod contradict a completely stuck publisher; client/topic-specific degradation remains plausible.
- The reported 3,100 publish errors and 37 failed spans have unspecified sampling scopes and cannot be reconciled as equivalent counts.
- Current healthy replacement pods cannot rule out incident-time resource pressure or failures.
- Histogram distortion, event loss and the initiating publisher failure remain unproven; absent access is not negative evidence.

## Deep Dive Findings

{
  "status": "partially_verified",
  "workload": "links-api",
  "route": "GET /links/r/2/:link_data",
  "root_cause_confidence": "low",
  "conclusion": "Awaited publishing explains how publisher delays can block redirects. Why publishing began timing out remains unproven; incident logs, traces and metrics remain inaccessible.",
  "findings": [
    {
      "finding": "The legacy publisher retains a shared client and cached topic instances; its error handler logs failures without recreating them.",
      "evidence": "common/clients/pubsub.ts:9-39,50-59 in local checkout 5c038e5c0e7395b11222bcf019246b16391c286c.",
      "assessment": "Consistent with persistent client-local degradation, but does not prove a stuck gRPC connection or absent SDK recovery.",
      "limitation": "Local source has not been matched to the incident image."
    },
    {
      "finding": "The installed legacy Pub/Sub SDK is 2.19.4 and configures a 60-second initial RPC timeout.",
      "assessment": "Consistent with reported 60-second Publish spans; timeout configuration does not establish the initiating failure."
    },
    {
      "finding": "The reread Slack thread reports both failed and successful publishes on the affected pod.",
      "reported_evidence": {
        "affected_pod": "links-api-57fcb4f78b-6gps2",
        "publish_spans": "37 DeadlineExceeded at 60 seconds; 309 successful within 100ms.",
        "peer_comparison": "Eight peer pods reportedly had zero matching publisher errors.",
        "client_comparison": "platform-core/pubsub reportedly had zero errors on the affected pod."
      },
      "assessment": "This challenges the broad claim that every publish on the pod failed. Client/topic-specific degradation remains plausible.",
      "verification": "Slack statements verified; underlying traces and logs not retrieved.",
      "source_url": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796068398961179"
    },
    {
      "finding": "The redirect awaits Promise.allSettled over click side effects before returning its URL.",
      "evidence": "apps/links/src/redirection/redirection.service.ts:79-84; apps/links/src/helpers/redirectionHelper.ts:750-759.",
      "assessment": "A pending publish can delay the redirect even when failures are eventually swallowed. Event loss is not established by a timeout alone."
    }
  ],
  "access_checks": {
    "path": "Existing authenticated CLI sessions; no native browser or ClickStack connector available.",
    "slack": "auth.test succeeded; complete alert thread retrieved.",
    "grafana": "GET /api/org returned 401 Unauthorized.",
    "hyperdx": "GET /api/sources returned 401; automatic refresh failed with Chromium bootstrap_check_in Permission denied.",
    "delegation": "Subagent launch failed because its thread context could not be loaded."
  },
  "impact_verification": {
    "reported_latency_seconds": 94,
    "request_count": null,
    "affected_request_count": null,
    "histogram_buckets": null,
    "alert_expression": null,
    "histogram_artifact": "Unverified",
    "event_loss": "Unverified"
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "log_access_url": "https://hyperdx.clickhouse.cloud",
  "remaining_evidence_needed": [
    "Affected-pod and peer logs covering 2026-11-30 23:07 IST through 2026-12-01 01:35 IST, with topic, client and transport errors.",
    "Raw traces linking delayed redirects to failed publishes and distinguishing successful publisher clients.",
    "Route histogram buckets, counts and deployed alert expression.",
    "Incident image source revision and publisher configuration."
  ],
  "recommended_action": "Restore read access to ClickStack and Grafana, then verify the client-specific failure before assigning a transport root cause. Validate the proposed redirect wait bound separately from event-delivery reliability."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22links-api%22%0Aresource.labels.cluster_name%3D%22web-users-servers-usc1-prd-cluster%22%0Aseverity%3E%3DERROR;timeRange=2026-11-30T18%3A42%3A00Z%2F2026-11-30T18%3A52%3A00Z?project=highlevel-backend)

### Related incidents
- [Latency measurement caveat and inferred event loss — 1 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796068398961179)
- [Production links pipeline succeeded during mitigation — 1 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796068656754739)
- [Restart reportedly restored normal latency — 1 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796069141871179)
- [Permanent fix awaiting review and QA — 1 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796070814846459)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 795.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 121.9s | ✗ grafana: expired |
| grafana-worker | worker | 33.9s | ✓ |
| kubectl-worker | worker | 96.1s | ✓ |
| log-explorer-worker | worker | 165.0s | ✓ |
| slack-worker | worker | 52.0s | ✓ |
| triage | worker | 15.8s | ✓ |
| triage_llm_ranking | decision | 35.4s | ✓ |
| deep_dive_pass_1 | worker | 91.0s | ✓ |
| follow_up_check | decision | 11.0s | ✓ |
| deep_dive_pass_2 | worker | 66.6s | ✓ |
| follow_up_check | decision | 11.0s | ✓ |
| deep_dive_pass_3 | worker | 76.5s | ✓ |
| cross_validation | worker | 19.1s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IXMMBYYPQ237J|#141325 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&alert_id=9920035754859090655|source>*) cluster: web-users-servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `links-api` route `/links/r/2/:link_data` [GET] on web-users-servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 94s dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/ghl-http-api-metrics/http-api-metrics?orgId=1&from=now-1h&to=now&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-sub_team=conversations&var-app=links-api&var-route=/links/r/2/:link_data&var-method=GET|here> *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IXMMBYYPQ237J|#141325 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=9920035754859090655|source>*) cluster: web-users-servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `links-api` route `/links/r/2/:link_data` [GET] on web-users-servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 94s dashboard_link: <https://prod.grafana.leadconnectorhq.com/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=web-users-servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=links-api&amp;var-route=/links/r/2/:link_data&amp;var-method=GET|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T00:32:41.823Z*