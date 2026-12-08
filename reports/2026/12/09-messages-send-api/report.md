# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-08-edbe3132
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: servers-usc1-prd-cluster
**Channel**: slack
**Detected**: 2026-12-08T23:02:54.442Z
**Status**: delivering

## Root Cause

**Summary**: A real latency incident with increased errors is supported by Grafana and independent log-volume metrics. Shared dependency degradation is plausible, but Firestore attribution, the underlying trigger and retry/backoff amplification are unproven. Obtain cluster-scoped errors and affected-route traces before selecting a mitigation or recommending rollback.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: error_spike
**Details**: Real latency incident: route p95 peaked at 36.27s versus a seven-day median of 0.892s, with 5xx reaching 0.394% at 04:25 IST. Cross-cluster application ERROR counts subsequently peaked at 2,962/min versus 3–9/min. Traffic was within historical range; CPU saturation is unproven. Grafana reported zero restarts. Concurrent send, workflow-send and inbound alerts suggest a shared dependency, but do not establish causation. Historical Firestore latency candidates are plausible leads, not confirmed matches.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: shared `(default)` Firestore degradation is the strongest lead, but the underlying trigger is unverified.

Need production ClickStack traces and cluster-scoped logs for 04:20–04:35 IST to link RPC failures, retries/backoff and application errors; Firestore service diagnostics to identify the trigger; and Jenkins build provenance for digest `84bd7971…` to assess PR #39636’s inclusion and relevance.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms a latency and error-rate anomaly: p95 36.27s and 5xx 0.394% at 04:25 IST. Traffic remained within historical range; zero restarts were reported. Does not identify a dependency failure. | ✓ |
| Cloud Monitoring log histogram | Independently confirms application ERROR volume increased from 3–9/min to 2,962/min at 04:30:54–04:31:54 IST, but aggregates across clusters and provides no error contents. | ✓ |
| Slack | Reports concurrent send, workflow-send and inbound latency alerts across two clusters. Supports broader impact, but alerts may repeat the same metric source and contain no human-confirmed RCA. | ✓ |
| Kubernetes and deep dive | Access failures prevented pod inspection, production trace retrieval, Firestore diagnostics and deployment provenance verification. These checks provide no causal corroboration. | ✗ |

### Discrepancies
- The application ERROR peak follows the sampled latency peak by approximately 6–7 minutes; matching onset and request-level correlation are unverified.
- Grafana is scoped to servers-usc1-prd-cluster; log counts aggregate across clusters and cannot establish the affected cluster's error volume.
- Firestore degradation is a prior-pass hypothesis; the supplied findings contain no Firestore RPC measurements, error contents or traces establishing its causal role.
- Falsification remains incomplete: verify the affected request path uses the suspected Firestore database and that failing or slow RPC spans explain request latency. Normal RPC latency during slow requests would weaken this hypothesis.
- CPU saturation and event-loop blocking remain unchecked. Surviving pod timestamps do not prove deployment absence; PR #39636 inclusion is unverified. Latest latency remained elevated at 04:45 IST.

## Deep Dive Findings

{
  "status": "blocked",
  "confidence": "low",
  "summary": "No new causal evidence was obtained. Shared Firestore degradation remains the leading hypothesis from prior-pass metrics; its trigger, request-level retry behavior and deployed PR inclusion remain unverified.",
  "window": {
    "ist": "2026-12-09 04:20–04:35",
    "utc": "2026-12-08T22:50:00Z/2026-12-08T23:05:00Z"
  },
  "findings": [
    {
      "area": "Production logs and traces",
      "result": "No ClickStack connector is exposed. A fresh HyperDX authentication check using the saved session returned HTTP 401. No production logs or traces were retrieved.",
      "limitation": "Cannot link Firestore failures, retries or backoff to the affected route."
    },
    {
      "area": "Firestore diagnostics",
      "result": "Fresh operations-list request for highlevel-backend/(default) returned HTTP 403: The caller does not have permission.",
      "limitation": "Provider-side trigger remains unknown; operations listings alone would not establish service health."
    },
    {
      "area": "Deployment provenance",
      "result": "Jenkins build 1785 lookup failed TLS hostname validation. GitHub's connector rejected PR #39636 access because the caller IP is outside the organization's allow list. Local git history search found no matching PR number.",
      "limitation": "Neither inclusion of PR #39636 in digest 84bd7971… nor its causal relevance is established.",
      "sources": [
        "https://jenkins.servers.stg.msgsndr.net/job/production/job/crm/job/crm-conversations-servers/1785/",
        "https://github.com/GoHighLevel/marketplace-backend/pull/39636"
      ]
    }
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "next_action": "Obtain authenticated production ClickStack access, provider diagnostics and Jenkins build-to-digest provenance. Correlate affected-route spans with Firestore RPC failures before attributing the trigger or recommending rollback.",
  "approval_blocker": "Automatic approval review rejected the outside-sandbox read-only Jenkins lookup with 'approval request failed'; no further reason was supplied."
}

## Evidence

### Dashboards (incident window)
- [p95 latency — conversations-messages-send-api (36.27s at 04:25 IST)](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769174000&to=1796772774000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-messages-send-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=8)
- [5xx rate — conversations-messages-send-api (0.394% incident peak)](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769174000&to=1796772774000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-messages-send-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=5)
- [Route traffic — conversations-messages-send-api (incident peak below baseline p95)](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769174000&to=1796772774000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-messages-send-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=2)

### Related incidents
- [Workflow-send latency 33.76s on servers cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796770981432409)
- [Internal inbound latency 36.23s on web-users cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796771069774049)
- [Same send API latency 35.98s on web-users cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796771076322879)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 945.8s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.1s | ✓ |
| grafana-worker | worker | 134.6s | ✓ |
| kubectl-worker | worker | 70.1s | ✓ |
| log-explorer-worker | worker | 56.8s | ✓ |
| slack-worker | worker | 72.9s | ✓ |
| triage | worker | 16.8s | ✓ |
| triage_llm_ranking | decision | 54.2s | ✓ |
| deep_dive_pass_1 | worker | 273.1s | ✓ |
| follow_up_check | decision | 12.7s | ✓ |
| deep_dive_pass_2 | worker | 127.6s | ✓ |
| follow_up_check | decision | 14.3s | ✓ |
| deep_dive_pass_3 | worker | 86.6s | ✓ |
| cross_validation | worker | 23.8s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IA5DCJP6AIMXL|#142671 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=12840769671659952802|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-messages-send-api` route `/conversations/messages` [POST] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 34.077962577962s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=conversations-messages-send-api&amp;var-route=/conversations/messages&amp;var-method=POST|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IA5DCJP6AIMXL|#142671 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=12840769671659952802|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-messages-send-api` route `/conversations/messages` [POST] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 34.077962577962s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=conversations-messages-send-api&amp;var-route=/conversations/messages&amp;var-method=POST|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T23:31:09.265Z*