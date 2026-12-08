# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-08-4c8606f5
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-08T14:29:53.668Z
**Status**: delivering

## Root Cause

**Summary**: The route-level 5xx anomaly is supported, but no causal mechanism meets the two-independent-source requirement. Five-second deadline expiry remains a hypothesis based on historical QA. Falsification requires incident request/trace-linked terminal statuses, durations and fallback outcomes: upstream, authentication, limiter or fallback errors without deadline expiry would contradict timeout attribution. Deployment and CPU causation remain unproven.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: POST /conversations/grammar/check on conversations-api recorded 298 5xx responses among 23,135 requests over 15 minutes: 1.288%, above the 1% threshold and 0.698% seven-day aggregate baseline. Traffic was approximately twice the seven-day average, but seasonality and resource saturation are unverified. Container-wide errors were elevated without an isolated spike; route-specific logs and pod health were inaccessible.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: five-second deadline expiry is the leading hypothesis, but the root cause is unverified. Deployment and CPU throttling are not established causes.

Need request/trace-linked terminal errors and fallback outcomes, the running image’s source provenance, and failing-pod resource metrics correlated with request failures.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms elevated route-specific 5xx: 298/23,135 requests (1.288%) versus a 0.698% seven-day baseline. Does not identify terminal status, failing pods or timeout causation. | ✗ |
| Cloud Monitoring | Container-wide ERROR counts were elevated but generally declined during the alert window. Route-specific log access was denied; timeout-to-5xx correlation remains unverified. | ✗ |
| Slack | Historical QA reported approximately 5.45-second grammar-check 504s. This supports timeout plausibility, but the current alert thread contains no corroborating replies. | ✗ |
| Jenkins and Grafana image metadata | Independently establish running-image provenance at commit 0c7e5dbddef66a3d92bf01a927500fc9affd6e94. Neither establishes deployment causation or the incident failure mechanism. | ✗ |

### Discrepancies
- The alert's 1.654% and measured 1.288% use different evaluation windows; panel 14 also ignores the cluster filter. They are not directly comparable.
- The 282 and 298 estimated failures were measured at different times and should not be treated as conflicting counts.
- Build 1785 promoted the image built by 1782; its checkout is not the running source revision. Build 1784 deployed marketplace-links.
- Unavailable pod/log checks and unperformed cross-channel checks cannot establish absence of restarts, tenant skew or infrastructure impact.

## Deep Dive Findings

{
  "status": "partially_verified",
  "summary": "Running-image source provenance is now established. Incident terminal errors, fallback outcomes and failing-pod resource correlation remain unverified; five-second deadline expiry remains a hypothesis.",
  "new_findings": {
    "image_provenance": {
      "source_commit": "0c7e5dbddef66a3d92bf01a927500fc9affd6e94",
      "build": 1782,
      "promoted_by_build": 1785,
      "manifest_list_digest": "sha256:c5fa349188688879ff89d0c83ad1a8e8b4d0e6a34eca47aa9439e1f3ae73ecd2",
      "image_config_digest": "sha256:1a660c9a7df5c191bf8ec4d5cd6b4d354f522b37447d7daed2d82c40ec85852d",
      "evidence": "Build 1782 checked out this source commit and exported both digests. Build 1785 promoted the matching manifest. At 20:00 IST, Grafana reported the matching config digest for all 242 conversations-api containers in the affected cluster.",
      "confidence": "high",
      "correction": "Build 1785 checkout commit 1efe2489 is not the running image's source commit. Build 1784 deployed marketplace-links."
    },
    "request_metrics": {
      "window_ist": "2026-12-08 19:45–20:00",
      "estimated_5xx_count": 282,
      "pod_attribution": "Unavailable from http_requests_total: the four returned series identify scrape shards, with no pod, request or trace labels.",
      "terminal_status": "The status label is grouped as 5XX; this metric cannot distinguish 500, 503 and 504.",
      "interpretation": "Workload resource maxima cannot be joined to failing requests using this metric."
    }
  },
  "root_cause": {
    "verified": false,
    "leading_hypothesis": "Five-second deadline expiry.",
    "alternatives_remaining": [
      "Grammar-engine stream or upstream failure.",
      "Fallback failure.",
      "Redis limiter failure."
    ],
    "deployment_or_cpu_causation": "Not established."
  },
  "limitations": [
    "Prior Cloud Logging permission denial and unavailable HyperDX session remain unresolved; rejected refresh actions were not repeated.",
    "GitHub connector could not retrieve the identified revision because the organization's IP allow list rejected access. That revision was also unavailable in the local checkout.",
    "Parallel-agent execution failed to initialize; checks were completed directly."
  ],
  "access_path": "Grafana CLI with validated saved session; Jenkins read-only requests using existing netrc credentials; read-only SQLite.",
  "metric_queries_used": [
    "sum by (pod,pod_name,status) (increase(http_requests_total{container=\"conversations-api\",cluster=\"web-users-servers-usc1-prd-cluster\",method=\"POST\",route=\"/conversations/grammar/check\",status=~\"5..\"}[15m]))",
    "http_requests_total{container=\"conversations-api\",cluster=\"web-users-servers-usc1-prd-cluster\",method=\"POST\",route=\"/conversations/grammar/check\",status=\"5XX\"}",
    "count by (image,image_id) (kube_pod_container_info{container=\"conversations-api\",cluster=\"web-users-servers-usc1-prd-cluster\"})"
  ],
  "metric_query_time_utc": "2026-12-08T14:30:00Z",
  "log_queries_used": [],
  "log_explorer_urls": [],
  "sources": {
    "image_build": "https://jenkins.servers.stg.msgsndr.net/job/production/job/crm/job/crm-conversations-servers/1782/consoleText",
    "image_promotion": "https://jenkins.servers.stg.msgsndr.net/job/production/job/crm/job/crm-conversations-servers/1785/consoleText",
    "grafana": "https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796739300000&to=1796740200000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck"
  },
  "next_required_evidence": "Incident grammar-check logs joined by request or trace ID, including terminal HTTP status, timedOut, errorStatus, latencyMs, fallback attempts/outcomes and pod name. Use those pod identities to correlate failures with contemporaneous throttling and event-loop metrics."
}

## Evidence

### Dashboards (incident window)
- [5xx percentage — conversations-api grammar check remains above 1%](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796738393668&to=1796740573000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck&var-pod_name=All&viewPanel=14)
- [Request volume — conversations-api grammar check by response status](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1796738393668&to=1796740573000&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fgrammar%2Fcheck&var-pod_name=All&viewPanel=1)

### Related incidents
- [Grammar timeout and fallback fix: production deployment and QA — 3 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796287998877399)
- [Grammar QA documents remaining five-second timeouts and fallback test limits](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796110064174619)
- [Conversations API token-rotation deployment — 8 Dec](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1796726016952149)
- [Trigger-link changes deployed before grammar alert — 8 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796709063370989)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1005.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.5s | ✓ |
| grafana-worker | worker | 123.5s | ✓ |
| kubectl-worker | worker | 61.2s | ✓ |
| log-explorer-worker | worker | 83.8s | ✓ |
| slack-worker | worker | 110.8s | ✓ |
| triage | worker | 21.1s | ✓ |
| triage_llm_ranking | decision | 41.8s | ✓ |
| deep_dive_pass_1 | worker | 177.6s | ✓ |
| follow_up_check | decision | 15.3s | ✓ |
| deep_dive_pass_2 | worker | 182.1s | ✓ |
| follow_up_check | decision | 17.9s | ✓ |
| deep_dive_pass_3 | worker | 140.1s | ✓ |
| cross_validation | worker | 26.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ILEDJEZ6L8TU8|#142605 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.653944020356234 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ILEDJEZ6L8TU8|#142605 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=17425008581343681945|source>*) app: conversations-api route: /conversations/grammar/check method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.653944020356234 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T14:47:02.729Z*