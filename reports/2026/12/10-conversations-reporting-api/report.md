# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-10-038f8b81
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-10T17:32:40.989Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. Slack establishes reported multi-route symptoms, but no causal chain has support from two independent sources. Restore telemetry access and correlate incident versus baseline request/error counts, application errors, search performance and pod health before attributing the incident to OpenSearch, deployment or capacity.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: Slack reports concurrent 5XX threshold breaches on conversations-reporting-api: dashboard 3.596%, emails 2.930%, contacts 1.607%, plus contacts latency of 120s. CRM-conversations is an ownership label, not the container. Metrics, logs, absolute error counts and baseline remain unverified because access failed; unavailable results do not establish healthy infrastructure. No historical candidate matches the affected routes or establishes the current cause.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct; no evidence points elsewhere. Elasticsearch involvement and deployment causality remain unproven.

Restore telemetry access and obtain route request/error counts, onset and baseline, ERROR/WARN logs, search latency, CPU/memory/event-loop/pod health for 23:02–23:08 IST and the preceding baseline. Verify the deployed revision and its relationship to build 1818 before assigning root cause.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Reports concurrent reporting-route 5XX alerts and 120s contacts latency during 23:02–23:08 IST. Confirms reported symptoms, not their cause. | ✓ |
| Grafana | Access failed; error counts, baseline, resource pressure and event-loop health remain unverified. | ✗ |
| Kubernetes and Jenkins | Access failed; pod health, deployed revision and relationship to build 1818 remain unverified. | ✗ |
| Logs | Initial histogram used the incorrect container label CRM-conversations. Corrected telemetry was inaccessible; no current error pattern or causal mechanism was established. | ✗ |
| Historical investigation | An unconfirmed contacts-route incident suggests OpenSearch search-pool saturation as a hypothesis only; it provides no independent evidence for this incident. | ✗ |

### Discrepancies
- Dashboard 5XX was 2.613% in the supplied payload versus 3.596% in retrieved Slack content; evaluation timing remains unverified.
- The deep dive corrected triage's no-historical-match claim, but the matching investigation has rca_confirmed=0.
- Build 1818 success was reported 4h 21m before the alert, outside the two-hour deployment-check window; temporal proximity does not establish causality.
- Unavailable checks, empty arrays and false/none fields do not establish healthy infrastructure, absent errors or recovery.
- Falsification remains incomplete: verify current deployed routes use the suspected search dependency and whether search failures precede and correlate with absolute HTTP error counts; normal search behavior would weaken that hypothesis.

## Deep Dive Findings

{
  "status": "blocked",
  "workload": "conversations-reporting-api",
  "window_ist": "2026-12-10 23:02–23:08",
  "window_utc": "2026-12-10T17:32:00Z–17:38:00Z",
  "root_cause": null,
  "findings": [
    {
      "finding": "Telemetry access remains unavailable.",
      "evidence": "Existing Grafana CLI session validation against the current host failed with ECONNRESET. No metrics or ClickHouse queries executed."
    },
    {
      "finding": "Build 1818 and the deployed revision remain unverified.",
      "evidence": "Jenkins build metadata request failed with connection reset. Kubernetes deployment lookup failed against 10.68.64.2:443 with connection reset and deadline exceeded."
    },
    {
      "finding": "A historical candidate does match the contacts route, correcting the previous no-match assessment.",
      "source": "Local SQLite investigation_runs: inv-2026-08-12-3811b877",
      "evidence": "Stored findings describe OpenSearch search-pool saturation and rejected_execution_exception in getEmailContacts producing POST /conversations-reporting/contacts HTTP 500s.",
      "qualification": "rca_confirmed=0. This is an unconfirmed historical hypothesis, not evidence of the current cause."
    }
  ],
  "unverified": [
    "Absolute request/error counts, onset and preceding baseline",
    "Current ERROR/WARN patterns and search latency",
    "CPU, memory, event-loop lag and pod health",
    "Deployed image/revision and relationship to build 1818",
    "Elasticsearch involvement, deployment causality and recovery"
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "limitations": [
    "Correlator delegation failed because the executor could not load thread context.",
    "Unavailable telemetry does not establish healthy infrastructure or recovery."
  ],
  "next_action": "Restore authorized connectivity to Grafana, Jenkins and the Kubernetes API; then obtain incident and baseline telemetry and compare the running image with build 1818.",
  "approval_blocker": "Automatic approval rejected outside-sandbox Grafana, Jenkins and Kubernetes retries because approval could not be obtained."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-reporting-api%22%0AhttpRequest.status%3E%3D500;timeRange=2026-12-10T17%3A17%3A40Z%2F2026-12-10T17%3A37%3A40Z?project=highlevel-backend)

### Related incidents
- [Production pipeline 1818 succeeded for reporting API — 10 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796908308104029)
- [Emails API simultaneous 5XX spike — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924263459529)
- [Contacts API simultaneous 5XX spike — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924261449289)
- [Contacts API latency reached 120s — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924262931009)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 686.7s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.0s | ✗ grafana: unknown |
| grafana-worker | worker | 39.2s | ✓ |
| kubectl-worker | worker | 80.0s | ✓ |
| log-explorer-worker | worker | 67.0s | ✓ |
| slack-worker | worker | 93.8s | ✓ |
| triage | worker | 25.0s | ✓ |
| triage_llm_ranking | decision | 41.7s | ✓ |
| deep_dive_pass_1 | worker | 92.6s | ✓ |
| follow_up_check | decision | 15.4s | ✓ |
| deep_dive_pass_2 | worker | 74.9s | ✓ |
| follow_up_check | decision | 16.1s | ✓ |
| deep_dive_pass_3 | worker | 110.3s | ✓ |
| cross_validation | worker | 27.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IC3LXIUZTE2J9|#142942 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=4252712661009175938|source>*) app: conversations-reporting-api route: /conversations-reporting/dashboard/:type method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-reporting-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 2.6134800550206325 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-reporting-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IC3LXIUZTE2J9|#142942 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=4252712661009175938|source>*) app: conversations-reporting-api route: /conversations-reporting/dashboard/:type method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-reporting-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 2.6134800550206325 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-reporting-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-10T17:46:13.704Z*