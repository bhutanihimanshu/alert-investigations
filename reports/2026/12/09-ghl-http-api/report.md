# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-08-393b1580
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: live-us-central1-cluster
**Channel**: slack
**Detected**: 2026-12-08T23:02:48.873Z
**Status**: delivering

## Root Cause

**Summary**: A substantial links-api redirect latency anomaly is established, but its cause remains unknown. Firestore-related waiting is plausible; RPC slowness, retries and other awaited side effects cannot yet be distinguished. Obtain incident request traces and reconcile deployed-image identity before attributing the delay.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: none
**Details**: The primary anomaly is latency, which the allowed categories omit: links-api GET /links/r/2/:link_data reached p99 104.8s and p95 45.11s versus seven-day maxima of 22.53s and 5.57s. No matching traffic surge, CPU saturation, memory growth or restart was observed. Five nearby latency notifications across two additional clusters suggest possible shared dependency degradation but do not establish simultaneous onset. Log counts are cross-cluster and lack a baseline; log contents and Kubernetes state were inaccessible. Historical candidates 1–2 suggest Firestore waiting as a hypothesis only; retrieval matched generic CRM-conversations labels, not this route.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct: Firestore-related waiting is the leading explanation, but the underlying cause is unconfirmed.

Need slow-request traces separating RPC duration, retries/backoff and other waits; database/network events around 04:15 IST; and the deployed image’s commit and dependency versions to verify the redirect’s dependency path.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms route latency degradation: p99 peaked at 104.8s and p95 at 45.11s. No matching traffic surge, resource growth or restart; dependency waiting is not directly measured. | ✓ |
| Slack | Corroborates latency notifications, but these derive from monitoring and are not independent causal evidence. Nearby alerts across other clusters suggest broader impact without proving simultaneous onset. | ✓ |
| Local source inspection | Confirms Firestore reads and other awaited side effects can delay redirects. Establishes plausible mechanisms, but neither incident execution nor the deployed implementation is verified. | ✓ |
| Cloud Monitoring and logs | Cross-cluster ERROR counts peaked at 81/min near the latency peak. Missing baseline and inaccessible log contents prevent linking these errors to the affected route or cluster. | ✗ |
| Kubernetes | Access failed; pod health, events, resource limits and deployed revision provide no independent corroboration. | ✗ |

### Discrepancies
- Source agreement supports latency symptoms and possible mechanisms; no two independent sources establish the causal chain.
- The registry digest begins 94c5ec5e9a7a, while Grafana reported image digest prefix 426a8a035bd7. Their relationship and the deployed commit remain unresolved.
- Local link reads use firebase-admin directly; coverage by the previously inspected @platform-core/firestore timer is unproven.
- Awaited session updates and click-event branches are alternative delay sources. Firestore attribution would be weakened by traces showing normal RPC durations and delays in these branches.
- Event-loop lag, backend/network events and recovery are unverified. Missing 5xx series and unavailable Kubernetes results do not establish absence of failures.

## Deep Dive Findings

{
  "workload": "links-api",
  "route": "GET /links/r/2/:link_data",
  "assessment": "Firestore-related waiting remains plausible, but neither the underlying trigger nor the latency contribution of retries is confirmed. Source inspection identifies additional awaited operations that could delay the redirect.",
  "root_cause_confidence": "low",
  "new_findings": [
    {
      "finding": "The local redirect path directly reads Firestore.",
      "evidence": "preProcessRequest awaits Link.getById; that method calls collectionRef().doc(id).get(). The base model defaults to firebase-admin.firestore(), unless its database is overridden.",
      "source": "apps/links/src/models/firestore/link.ts:21",
      "limitation": "This confirms the local dependency path, not the deployed implementation or which operation was slow."
    },
    {
      "finding": "Redirect latency includes awaited click side effects, not just document reads.",
      "evidence": "The controller redirects only after getTL completes. getTL awaits session creation and publishEvents; publishEvents waits for five branches through Promise.allSettled, including event publication, clicked-status handling and workflow resumption.",
      "source": "apps/links/src/redirection/redirection.service.ts",
      "implication": "A slow side-effect branch can delay an otherwise successful redirect. Request traces must distinguish preprocessing, session/contact updates and click-event completion.",
      "limitation": "These branches are conditional; their execution during the incident is unverified."
    },
    {
      "finding": "The image digest exists in the registry, but its deployed commit remains unresolved.",
      "evidence": "gcloud container images describe successfully returned the supplied marketplace-links digest. Artifact provenance lookup failed with USER_PROJECT_DENIED for containeranalysis.googleapis.com.",
      "image_digest": "sha256:94c5ec5e9a7ace2861de4a2fd4385ceb9aa4e2eb65f2639940797b3cf652f359"
    }
  ],
  "local_source_snapshot": {
    "commit": "5c038e5c0e7395b11222bcf019246b16391c286c",
    "inspected_redirect_files_modified": false,
    "installed_package_versions": {
      "@platform-core/firestore": "4.0.2",
      "@google-cloud/firestore": "7.11.6",
      "google-gax": "4.6.1",
      "@grpc/grpc-js": "1.14.4"
    },
    "limitation": "Local package versions are not verified against the deployed image or every nested dependency resolution."
  },
  "counterevidence": [
    "The inspected route uses firebase-admin directly for link reads; coverage by the previously inspected @platform-core/firestore timer must be demonstrated rather than assumed.",
    "Awaited non-read operations prevent attributing the entire route latency to Firestore document reads.",
    "SQLite links-api history describes Redis, CPU and restart incidents whose signatures differ from the supplied incident metrics."
  ],
  "limitations": [
    "No new request traces, log entries or database/network events were retrieved.",
    "The GCP skill documents production Cloud Logging migration to ClickStack; no native ClickStack or browser connector was available. Previous HyperDX authentication failure remains unresolved.",
    "Parallel delegation failed to load child context.",
    "No production changes or messages were sent."
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "next_evidence_needed": [
    "ClickStack traces for 9 December 04:10–04:40 IST (8 December 22:40–23:10 UTC), separating RPC attempts, backoff, session updates and click-event branches.",
    "Build provenance and dependency lockfile for the verified image digest.",
    "Database backend and network events aligned with the reported 04:15 IST onset."
  ]
}

## Evidence

### Dashboards (incident window)
- [p99 latency — links-api redirect route (104.8s at 04:30 IST)](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796771400000&var-datasource=ber8nnhvgsjy8f&var-cluster=live-us-central1-cluster&var-sub_team=conversations&var-app=links-api&var-route=%2Flinks%2Fr%2F2%2F%3Alink_data&var-method=GET&viewPanel=7)
- [Request volume — links-api redirect route (no sustained surge at onset)](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796771400000&var-datasource=ber8nnhvgsjy8f&var-cluster=live-us-central1-cluster&var-sub_team=conversations&var-app=links-api&var-route=%2Flinks%2Fr%2F2%2F%3Alink_data&var-method=GET&viewPanel=2)

### Related incidents
- [Links deployment and production sanity reported — 8 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796709063370989)
- [Send API latency 32.19s, servers cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796770974442039)
- [Workflow send API latency 33.76s, servers cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796770981432409)
- [Internal inbound API latency 36.23s, web-users cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796771069774049)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 882.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.9s | ✓ |
| grafana-worker | worker | 121.6s | ✓ |
| kubectl-worker | worker | 73.9s | ✓ |
| log-explorer-worker | worker | 61.8s | ✓ |
| slack-worker | worker | 81.7s | ✓ |
| triage | worker | 18.5s | ✓ |
| triage_llm_ranking | decision | 56.4s | ✓ |
| deep_dive_pass_1 | worker | 164.9s | ✓ |
| follow_up_check | decision | 12.2s | ✓ |
| deep_dive_pass_2 | worker | 171.8s | ✓ |
| follow_up_check | decision | 13.2s | ✓ |
| deep_dive_pass_3 | worker | 81.2s | ✓ |
| cross_validation | worker | 21.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IRUSDNUFBVVAF|#142670 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&alert_id=930519147742760365|source>*) cluster: live-us-central1-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `links-api` route `/links/r/2/:link_data` [GET] on live-us-central1-cluster is above threshold for the last 5 minutes current_value: 40.444444444444s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&from=now-1h&to=now&var-datasource=ber8nnhvgsjy8f&var-cluster=live-us-central1-cluster&var-sub_team=conversations&var-app=links-api&var-route=/links/r/2/:link_data&var-method=GET|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IRUSDNUFBVVAF|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IRUSDNUFBVVAF|#142670 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=930519147742760365|source>*) cluster: live-us-central1-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `links-api` route `/links/r/2/:link_data` [GET] on live-us-central1-cluster is above threshold for the last 5 minutes current_value: 40.444444444444s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=live-us-central1-cluster&amp;var-sub_team=conversations&amp;var-app=links-api&amp;var-route=/links/r/2/:link_data&amp;var-method=GET|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IRUSDNUFBVVAF|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T23:17:54.261Z*