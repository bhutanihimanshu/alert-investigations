# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-08-6f7bb8f0
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T19:09:46.576Z
**Status**: delivering

## Root Cause

**Summary**: A transient POST /conversations/messages 5XX burst is confirmed, concentrated at peak in web-users-servers-usc1-prd-cluster. Root cause remains undetermined. Obtain incident ERROR/WARN traces for Dec 8, 00:28–00:52 IST and correlate error signatures with requests and deployment provenance before attributing IAM, dependency or provider failures.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: error_spike
**Details**: POST /conversations/messages on conversations-messages-send-api exceeded 1% 5XX during 00:34–00:49 IST on Dec 8, peaking at 4.63%. All peak errors (2.867/s) came from web-users-servers-usc1-prd-cluster, affecting 45.14% of its route traffic. Overall traffic was below baseline; resource averages do not establish saturation. Container ERROR counts rose near onset, but log contents and pod health were inaccessible. Root cause remains unconfirmed.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct; no evidence establishes another cause. Resource metrics argue against sustained saturation or restarts.

Need authenticated production ClickStack ERROR/WARN traces for the affected workload and cluster, Dec 8, 00:28–00:52 IST, grouped by error signature, tenant, provider and scheduled-send status. Correlate trace/message IDs to distinguish IAM denial, dependency timeouts and provider failures; obtain deployment commit labels or Jenkins provenance to identify the incident-time Git revision.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms elevated route 5XX during Dec 8, 00:34–00:49 IST, peaking at 4.63%. All peak errors originated in the web-users cluster. Traffic was below baseline; metrics do not identify the failure mechanism. | ✓ |
| Cloud Monitoring log histogram | Container ERROR counts increased from 60 to 563 per minute near onset, independently corroborating an error burst. Error signatures, route and cluster attribution were unavailable. | ✓ |
| Slack | Reports broader Conversations slowness and downstream connection failures, but on different routes. No human diagnosis links these symptoms or the permission cleanup to this alert. | ✗ |
| Kubernetes, ClickStack and Jenkins | Access failures prevented verification of pod health, incident traces and deployed revision. These sources neither confirm nor refute a cause. | ✗ |

### Discrepancies
- Two independent sources corroborate an error anomaly, but none establishes the causal chain from trigger to route failures.
- Resource averages cannot exclude individual pod saturation; restarts, limits, throttling and event-loop lag were not verified.
- Log-result flags for skew and cross-container impact mean unassessed, not confirmed absent. The Log Explorer URL remains unverified.
- The observed threshold breach ended at 00:49 IST, substantially before OnCall resolution at 07:14:55 IST.
- Falsification remains incomplete: IAM attribution requires incident-time permission-denial traces and confirmation that failing requests used the affected permission; dependency/provider attribution requires matching traces. Historical suspicion and deployment timing alone are insufficient.

## Deep Dive Findings

{
  "status": "blocked",
  "root_cause": null,
  "confidence": "low",
  "summary": "The original alert identifies a different production ClickStack host than the previous pass queried. Requests to that host also timed out; no incident traces or deployment revision were retrieved.",
  "scope": {
    "workload": "conversations-messages-send-api",
    "route": "POST /conversations/messages",
    "cluster": "web-users-servers-usc1-prd-cluster",
    "window_ist": "2026-12-08 00:28–00:52",
    "window_utc": "2026-12-07T18:58:00Z/2026-12-07T19:22:00Z"
  },
  "new_findings": [
    {
      "finding": "The original alert links to hyperdx.platform.prd.msgsndr.net, source 6aa77741acd7321c4deda7ba. The previous pass queried hyperdx.clickhouse.cloud.",
      "source": "Local investigation state.json, alert.messageText"
    },
    {
      "finding": "The existing HyperDX CLI supports HYPERDX_URL. GET /api/sources against the production host timed out after 30 seconds; a separate connectivity check timed out after 15 seconds.",
      "limitation": "No HTTP authentication response was received. Production session validity and log permissions remain unknown."
    },
    {
      "finding": "Read-only Jenkins build 1779 metadata retrieval timed out after 20 seconds.",
      "git_revision": null
    },
    {
      "finding": "Local investigation history contains a suspected Cloud Tasks IAM regression, but its narrative explicitly leaves incident-specific causation unverified.",
      "limitation": "Historical suspicion cannot establish this incident's cause."
    }
  ],
  "trace_findings": {
    "error_signatures": null,
    "tenant_distribution": null,
    "provider_distribution": null,
    "scheduled_send_distribution": null,
    "trace_message_correlation": null
  },
  "hypothesis_assessment": "IAM denial, dependency timeouts and provider failures remain indistinguishable without incident traces. Supplied resource metrics do not establish sustained saturation.",
  "log_queries_used": [],
  "log_explorer_urls": [],
  "access_url": "https://hyperdx.platform.prd.msgsndr.net",
  "required_next_evidence": "Authenticated production ERROR/WARN records for the specified window, including tenant, provider, scheduled-send status, trace/message IDs and commit labels; alternatively, Jenkins build provenance tied to the incident image.",
  "approval_blocker": "The approval mechanism rejected outside-sandbox ClickStack and Jenkins retries with 'approval request failed'; no further reason was supplied.",
  "changes_made": false
}

## Evidence

### Dashboards (incident window)
- [5XX percentage — conversations-messages-send-api: 4.63% peak at 00:47 IST](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796668779000&to=1796696095000&viewPanel=14&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-messages-send-api&var-method=POST&var-route=%2Fconversations%2Fmessages&var-pod_name=All)
- [Requests by status — conversations-messages-send-api: errors concentrated in web-users cluster](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796668779000&to=1796696095000&viewPanel=1&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-messages-send-api&var-method=POST&var-route=%2Fconversations%2Fmessages&var-pod_name=All)

### Related incidents
- [Conversations API slowness escalated to war room — 7 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796667448367139)
- [Twilio worker downstream failures and DLQ pressure — 7 Dec](https://gohighlevel.slack.com/archives/C09V0DTS8DC/p1796662758313169)
- [WhatsApp timeout mitigation reduced backlog; errors persisted — 7 Dec](https://gohighlevel.slack.com/archives/C0CHUA9QMAP/p1796665593543369)
- [Conversations permission cleanup reported deployed to production — 7 Dec](https://gohighlevel.slack.com/archives/C096N87SBFW/p1796632226867769)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1077.8s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.4s | ✗ grafana: unknown |
| grafana-worker | worker | 208.2s | ✓ |
| kubectl-worker | worker | 83.6s | ✓ |
| log-explorer-worker | worker | 88.4s | ✓ |
| slack-worker | worker | 137.1s | ✓ |
| triage | worker | 17.6s | ✓ |
| triage_llm_ranking | decision | 39.0s | ✓ |
| deep_dive_pass_1 | worker | 188.6s | ✓ |
| follow_up_check | decision | 13.9s | ✓ |
| deep_dive_pass_2 | worker | 124.1s | ✓ |
| follow_up_check | decision | 14.0s | ✓ |
| deep_dive_pass_3 | worker | 99.7s | ✓ |
| cross_validation | worker | 26.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|#142427 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=3568738954408293805|source>*) app: conversations-messages-send-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-messages-send-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 3.7376416686761544 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-messages-send-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|#142427 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=3568738954408293805|source>*) app: conversations-messages-send-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-messages-send-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 3.7376416686761544 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-messages-send-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T05:58:13.258Z*