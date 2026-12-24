# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-24-a1ac00e4
**Workload**: conversations-frontend-external-api
**Container**: conversations-frontend-external-api
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-24T18:51:03.922Z
**Status**: delivering

## Root Cause

**Summary**: API traffic and independent browser telemetry agree that substantially less activity reached the observed systems. Reduced demand is plausible, but the initiating cause remains unknown. Neither holiday effects, a deployment regression nor an infrastructure incident has a validated causal chain.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: none
**Details**: The anomaly is a traffic drop, which is absent from the allowed categories: approximately 300 req/s versus 939 req/s at the same time last week, down 68%. Available metrics show no concurrent application 5xx spike or restarts, but partial metric responses and unavailable Kubernetes evidence limit confidence. Cross-container error increases do not establish a shared infrastructure cause. None of the historical candidates matches the observed evidence; their shared Unknown category is insufficient for an RCA shortcut.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: reduced observed user activity supports reduced demand, but root cause is unconfirmed. Holiday effects and failures before users reach the API remain unresolved.

Need independent frontend sessions and draft actions by release version, hostname/route-specific Cloudflare failures and WAF actions, feature-flag audit history, and browser errors.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana API metrics | Traffic fell 68% versus the matching previous-week window. Partial responses limit confidence in the reported absence of 5xx and restarts. | ✓ |
| Frontend browser telemetry | Conversation journey sessions fell 72.3% and broader RUM sessions fell 67.9%, corroborating reduced observed activity independently of API metrics. RUM sampling was unchanged. | ✓ |
| Release and browser-error telemetry | Observed send failures and browser errors did not increase enough to explain the traffic loss. This weakens a broad frontend regression hypothesis but cannot exclude failures before telemetry loads. | ✓ |
| Application logs and Cloud Monitoring | Available data shows no alert-aligned service error spike. Eight ERROR records had empty message projections, preventing causal attribution. | ✓ |
| Cloudflare | Elevated stcdn 403 rates remain unexplained; no affected-path or client evidence connects them to the workload's traffic decline. | ✗ |
| Slack and Kubernetes | Slack provides no human-confirmed cause; automated observations are not independent corroboration. Kubernetes access failed. | ✗ |

### Discrepancies
- Reduced observed activity is corroborated; reduced demand and holiday causation are not established.
- The crossContainerInfraEvent=true label overstates a correlation heuristic: no shared infrastructure mechanism or workload impact was demonstrated.
- API metric responses were partial, Kubernetes evidence was unavailable, and GCP log queries were permission-denied; negative findings do not establish complete service health.
- Alert and weekly-comparison baselines differ, so their reported decline percentages are not directly interchangeable.
- Falsification remains incomplete: pre-telemetry failures, CDN path-specific blocking, draft-action regressions and feature-flag changes could explain fewer observed sessions. Required checks are edge request logs, draft instrumentation and flag audit history.

## Deep Dive Findings

{
  "workload": "conversations-frontend-external-api",
  "alert_time_ist": "2026-12-25T00:20:00+05:30",
  "status": "reduced_activity_independently_confirmed_root_cause_unconfirmed",
  "summary": "Independent browser telemetry corroborates substantially fewer active sessions. Observed conversation flows do not show a large release-related failure increase. Holiday demand remains plausible but unproven; route-specific edge failures and feature-flag changes remain unresolved.",
  "confidence": {
    "reduced_observed_activity": "high",
    "reduced_demand_explanation": "medium",
    "holiday_causation": "low"
  },
  "findings": {
    "independent_frontend_activity": {
      "comparison_window": "00:15–00:25 IST on December 18, 24 and 25; corresponding UTC dates below",
      "dates_utc": ["2026-12-17", "2026-12-23", "2026-12-24"],
      "conversation_journey_sessions": [9290, 7402, 2572],
      "conversation_journey_users": [8778, 6952, 2402],
      "journey_reported_sample_rate": 0.3,
      "all_frontend_rum_sessions": [11541, 9204, 3701],
      "conversation_route_rum_sessions": [3099, 2552, 981],
      "rum_sampling": {
        "client_sample_rate": 0.03,
        "server_sample_rate_ppm": 30000,
        "unchanged_across_windows": true
      },
      "interpretation": "Conversation journey sessions fell 72.3% versus last week; broader browser sessions fell 67.9%. These sources are independent of the alerting API's request logs.",
      "limitation": "These are sampled, reporting browser sessions. Users whose browsers never load telemetry remain invisible."
    },
    "release_comparison": {
      "incident_observed_app_versions": {
        "3426": {
          "message_send_events": 3269,
          "message_send_errors": 20,
          "message_send_error_percent": 0.61,
          "conversation_open_events": 4514,
          "conversation_open_errors": 5,
          "conversation_open_abandoned": 118
        },
        "3424": {
          "message_send_events": 408,
          "message_send_errors": 2,
          "message_send_error_percent": 0.49,
          "conversation_open_events": 836,
          "conversation_open_errors": 0,
          "conversation_open_abandoned": 8
        }
      },
      "previous_day_version_3424_message_send_error_percent": 0.8,
      "interpretation": "Observed send failures do not show a large regression on version 3426. Cohorts differ and are not randomized.",
      "limitations": [
        "No draft-specific flow was found in flow_registry; message-send activity is not a substitute for draft actions.",
        "Telemetry app_version values are not production Jenkins build numbers. Their exact artifact mapping was not verified."
      ]
    },
    "browser_errors": {
      "conversation_route_error_sessions": [80, 64, 29],
      "conversation_route_error_session_percent": [2.58, 2.51, 2.96],
      "conversation_route_asset_error_sessions": [2, 4, 0],
      "interpretation": "Browser errors persist, with a modest increase in affected-session proportion, but no observed increase proportional to the traffic loss. Zero observed asset failures does not establish universal asset availability.",
      "sentry_limitation": "The Grafana Sentry datasource health check failed with 'invalid or empty organization slug'; browser error evidence came from RUM."
    },
    "cloudflare": {
      "measurement": "Peak of 10-minute rates sampled during 18:45–18:55 UTC; incident versus matching previous-week window",
      "hostname_findings": {
        "rest.gohighlevel.com_503_rps": [194.65, 165.89],
        "backend.leadconnectorhq.com_503_rps": [3.81, 18.14],
        "services.leadconnectorhq.com_503_rps": [2.56, 8.78],
        "stcdn.leadconnectorhq.com_403_rps": [57.99, 6.58]
      },
      "waf_custom_block_rps": {
        "app.gohighlevel.com": [0.07, 0.025],
        "backend.leadconnectorhq.com": [0.615, 1.023],
        "services.leadconnectorhq.com": [3.023, 17.968],
        "stcdn.leadconnectorhq.com": [0.673, 0.588]
      },
      "interpretation": "Large gohighlevel.com 503 counts are concentrated on rest.gohighlevel.com, without an established connection to this workload. The stcdn 403 increase is real in this metric, but custom-WAF blocks changed little and browser telemetry did not establish a conversation asset failure.",
      "limitations": [
        "Available Cloudflare series provide hostname, status and WAF action, but no URL-path dimension.",
        "Hostname-specific rates are from a different metric family than prior zone aggregates and should not be treated as reconciled totals.",
        "Metric discovery returned partial responses; reported rate queries used deny_partial_response=1 and succeeded."
      ]
    },
    "feature_flags": {
      "identified_gate": "crm-ai-conv-recap",
      "source_evidence": "PR 14274 gates Recap through useStatsigGate(CONVERSATIONS_GATES.recap). The gate implementation supports configuration changes without deployment.",
      "audit_history": "Not obtained. Accessible frontend and production-log table catalogs did not expose a Statsig audit dataset; Slack search for the exact gate returned no matches.",
      "conclusion": "Source code identifies the control point, not whether its targeting or rollout changed during the incident."
    }
  },
  "remaining_checks": [
    "Obtain Statsig change history and exposure cohorts for crm-ai-conv-recap and conversation/draft-related flags.",
    "Inspect Cloudflare request logs for stcdn 403 paths, origin status, affected clients and rule IDs.",
    "Obtain draft-action instrumentation by frontend artifact version, including failures before API dispatch."
  ],
  "log_queries_used": {
    "window_definition": "Each query was bounded to 18:45:00–18:55:00 UTC on 2026-12-17, 2026-12-23 and 2026-12-24 using explicit timestamp predicates.",
    "frontend_sessions": "SELECT toDate(event_ts) day,env,count() events,uniqExactIf(session_id,session_id!='') sessions,uniqExactIf(user_id,user_id!='') users,groupUniqArray(10)(sample_rate) sample_rates FROM core_crm_frontend_performance.journey_events_narrow WHERE <window_definition on event_ts> AND flow_id LIKE 'conversations.%' GROUP BY day,env ORDER BY day",
    "release_flows": "SELECT toDate(event_ts) day,if(app_version IN (3426,3424,3377),toString(app_version),'other') version,flow_id,count() events,countIf(status='success') success,countIf(status='error') errors,countIf(status='abandoned') abandoned,uniqExactIf(session_id,session_id!='') sessions FROM core_crm_frontend_performance.journey_events_narrow WHERE <window_definition on event_ts> AND env='production' AND flow_id IN ('conversations.composer.message_send','conversations.inbox.conversation_open') GROUP BY day,version,flow_id ORDER BY day,version,flow_id",
    "browser_errors": "SELECT toDate(op_time) day,uniqExact(session_id) sessions,uniqExactIf(session_id,op='error.ref') error_sessions,uniqExactIf(session_id,op='asset.load' AND status='error') asset_error_sessions,countIf(op='error.ref') errors FROM frontend_observability.fobs_rum_events WHERE <window_definition on op_time> AND env='production' AND route ILIKE '%conversation%' GROUP BY day ORDER BY day",
    "draft_instrumentation": "SELECT flow_id FROM core_crm_frontend_performance.flow_registry WHERE flow_id ILIKE '%draft%'",
    "note": "Repeated timestamp predicates are abbreviated above; replace placeholders before execution."
  },
  "metric_queries_used": [
    "sum by (zone,host,status)(rate(cloudflare_zone_requests_status_country_host{zone=~\"gohighlevel.com|leadconnectorhq.com\",status=~\"5..|403|429\"}[10m]))",
    "sum by (host,action,source)(rate(cloudflare_zone_firewall_events_count{host=~\"app.gohighlevel.com|stcdn.leadconnectorhq.com|backend.leadconnectorhq.com|services.leadconnectorhq.com\",action!~\"log|skip\"}[10m]))",
    "Both queries repeated with offset 7d."
  ],
  "source_urls": {
    "frontend_dashboard": "https://grafana.platform.prd.msgsndr.net/d/frontend-mv-overview?orgId=1&var-env=dg0vxgq22mi9se&from=1798137900000&to=1798138500000",
    "log_explorer": "https://grafana.platform.prd.msgsndr.net/explore",
    "log_explorer_instructions": "Select Clickhouse CRM Frontend, UID dg0vxgq22mi9se, and execute the supplied SQL with expanded time predicates.",
    "deployment_thread": "https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798020539283049",
    "frontend_change": "https://github.com/GoHighLevel/ghl-crm-frontend/pull/14274"
  },
  "execution_limits": {
    "access": "Validated Grafana saved session and queried its read-only API; native Slack thread access plus validated Slack CLI search. GitHub connector hit an organization IP restriction; local gh reads succeeded.",
    "delegation": "Subagent startup failed; checks ran directly.",
    "scope": "Read-only findings. No production changes, messages, report publication or new orchestrator investigation."
  }
}

## Evidence

### Dashboards (incident window)
- [Request volume — conversations-frontend-external-api (about 301 req/s)](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-frontend-external-api&var-method=All&var-route=All&var-pod_name=All&from=1798136400000&to=1798140000000&viewPanel=16)
- [5xx responses — conversations-frontend-external-api (zero at incident)](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=web-users-servers-usc1-prd-cluster&var-container=conversations-frontend-external-api&var-method=All&var-route=All&var-pod_name=All&from=1798136400000&to=1798140000000&viewPanel=4)
- [CPU by pod — conversations-frontend-external-api (aggregate usage declined)](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-frontend-external-api&var-pod_name=All&from=1798136400000&to=1798140000000&viewPanel=16)
- [Memory by pod — conversations-frontend-external-api (aggregate within weekly range)](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=All&var-container=conversations-frontend-external-api&var-pod_name=All&from=1798136400000&to=1798140000000&viewPanel=30)

### Related incidents
- [Conversation Recap production rollout and QA confirmation — 24 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798020539283049)
- [Draft-deletion p99 SLO warning — 25 Dec](https://gohighlevel.slack.com/archives/C08BTNDDRUZ/p1798139289545039)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1409.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.2s | ✓ |
| grafana-worker | worker | 160.6s | ✓ |
| kubectl-worker | worker | 65.5s | ✓ |
| log-explorer-worker | worker | 135.6s | ✓ |
| slack-worker | worker | 94.2s | ✓ |
| triage | worker | 13.7s | ✓ |
| triage_llm_ranking | decision | 30.3s | ✓ |
| deep_dive_pass_1 | worker | 304.4s | ✓ |
| follow_up_check | decision | 11.5s | ✓ |
| deep_dive_pass_2 | worker | 199.0s | ✓ |
| follow_up_check | decision | 11.4s | ✓ |
| deep_dive_pass_3 | worker | 357.1s | ✓ |
| cross_validation | worker | 24.0s | ✓ |

## Alert Context

```
||:warning: warning *[drop] conversations-frontend-external-api: traffic 303 req/s vs 827 normally for this hour* Why it fired (rule in anomaly/rules.py, values at the peak): ✓ normal requests per second: 827 &gt;= 50.0 ✓ requests per second now: 303 &lt;= 331 ✓ held for 3 consecutive runs (15 min) Blast radius: 1 direct callers, 8 services within 2 hops. Top callers: public-gateway 365/s Dependencies alerting too (possible cause): marketplace-api <https://grafana.platform.prd.msgsndr.net/explore?orgId=1&amp;schemaVersion=1&amp;panes=%7B%22a%22%3A%7B%22datasource%22%3A%22ber8nnhvgsjy8f%22%2C%22queries%22%3A%5B%7B%22refId%22%3A%22A%22%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ber8nnhvgsjy8f%22%7D%2C%22expr%22%3A%22sum%28rate%28istio_requests_total%7Bsource_workload%3D%5C%22istio-ingress-web-devops-prd%5C%22%2Cdestination_workload%3D%5C%22conversations-frontend-external-api%5C%22%7D%5B5m%5D%29%29%22%2C%22legendFormat%22%3A%22req/s%22%2C%22range%22%3Atrue%7D%2C%7B%22refId%22%3A%22B%22%2C%22datasource%22%3A%7B%22type%22%3A%22prometheus%22%2C%22uid%22%3A%22ber8nnhvgsjy8f%22%7D%2C%22expr%22%3A%22sum%28rate%28istio_requests_total%7Bsource_workload%3D%5C%22istio-ingress-web-devops-prd%5C%22%2Cdestination_workload%3D%5C%22conversations-frontend-external-api%5C%22%7D%5B5m%5D%20offset%201w%29%29%22%2C%22legendFormat%22%3A%22req/s%20same%20time%20last%20week%22%2C%22range%22%3Atrue%7D%5D%2C%22range%22%3A%7B%22from%22%3A%221798127400000%22%2C%22to%22%3A%221798145400000%22%7D%7D%7D|Graph in Grafana> _anomaly-checker · drop:conversations-frontend-external-api:1798138200_ warning [drop] conversations-frontend-external-api: traffic 303 req/s vs 827 normally for this hour Why it fired (rule in anomaly/rules.py, values at the peak): ✓ normal requests per second: 827 >= 50.0 ✓ requests per second now: 303 <= 331 ✓ held for 3 consecutive runs (15 min) Blast radius: 1 direct callers, 8 services within 2 hops. Top callers: public-gateway 365/s Dependencies alerting too (possible cause): marketplace-api Graph in Grafana anomaly-checker · drop 1798138200
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-24T19:33:14.944Z*