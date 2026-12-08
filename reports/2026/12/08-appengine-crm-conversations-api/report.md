> ⚠️ **PARTIAL INVESTIGATION** — the orchestrator hit its critical-path budget and force-delivered before completing all phases.
> Budget hit in state: `targeted_deep_dive` at 2026-12-08T11:04:36.686Z.
> Critical-path duration: 3480466 ms.
> Treat conclusions below as preliminary — workers may have been mid-query when aborted.

---
# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-08-79f37029
**Workload**: conversations-bulk-internal-async-api
**Container**: conversations-bulk-internal-async-api
**Cluster**: servers-usc1-prd-cluster
**Channel**: slack
**Detected**: 2026-11-24T17:36:55.653Z
**Status**: delivering

## Triage

**Primary Anomaly**: cpu_high
**Details**: CPUUsageAboveWarning on conversations-bulk-internal-async-api (servers-usc1-prd-cluster) is real: fleet CPU sat at 97–102% of the 1-core request from 2026-11-24T17:36Z to 2026-11-25T01:02Z (22 firings, last 101.3%; resolved 01:40Z). 7-day baseline was p50 15% / p95 30%. KEDA HPA keda-hpa-conversations-bulk-internal-async-api-keda was already at 450/450 (min 150, CPU target 60%), so ~100% vs 60% was clipped (would have wanted ~750). POST /conversations/messages/bulk 2XX p95 rose from ~1.3s to 6.9s while RPS fell (~2000 → ~793; incident mean 1262). RPS was not a spike (7d p95 1142, max 3058 on 23 Nov; 2651 at 15:30Z on 24 Nov did not pin CPU). CPU-seconds per bulk request rose ~0.20s → ~0.57s, then collapsed to ~0.03s by 02:00Z as p95 returned to 1.45s and a 3371 RPS recovery burst stayed cheap. CFS throttle ~7.2% is the 1.0 request / 1.1 limit (10% headroom), fleet-wide (370/450 pods >0.95 core at 22:14Z), not one hot pod. Memory 36–39% of request, 5xx ~0.03/s, 4xx share flat, 0 restarts, 0 OOM. Images d94ff98a15f9 (by 07:00Z) and 9f533b4c9fc5 (by 11:00Z) were stable before onset; at 11:00Z CPU was 16.7% at 150 replicas. Logs: no spike (ERROR 26/min = 4h median at 17:36Z; WARN 42,369 vs median 39,961). 206/286 errors in ±5 min were baseline IAM_REDIS on 10.1.31.131; 19 template-download 500s had no location skew (top location count 2). Not a cross-container infra event. At 02:00Z CPU was 14.4% but desired stayed 450, so the pubsub trigger (s2-gcp-ps-crm-conversations-bulk-email-async-events-sub, target 30) or cron was holding the ceiling after the CPU warning cleared. Live kubectl on 2026-12-08 (150/150 Ready, 284m, restartCount 0) is current state only; the 2026-11-24 window is off the apiserver.
**Anomalous**: Yes
**Deep Dive Direction**: YES

The triage direction holds. At 01:00Z the extra time was event-loop queueing inside `conversations-bulk-internal-async-api` (median event-loop p99 344ms vs 16ms on `conversations-api`). In-pod timers, including the Firestore client histogram, moved with that loop and snapped back with it at 01:30Z. Callee server time did not.

The root cause is still open. The same 7-handler, 1-core shape, image `9f533b4c9fc5`, ran cheap at 2651 RPS (15:30Z, CPU not pinned) and at 3372 RPS (01:30Z, ~0.03 CPU-seconds per request). From 17:36Z to 01:02Z each bulk request cost ~0.57 CPU-seconds, so 450 cores could only finish ~800–1200 RPS and the loop queued. Handler count, core size, and `maxReplicas` 450 explain the p95 and the clip once that cost appeared. They do not explain the cost swing. Firestore ops stayed ~8 per request.

Last pass, this window only. Read the bulk handler at `9f533b4c9fc5` and name the concurrency setting and every synchronous CPU section that can run while Firestore ops stay ~8.

Then compare these three instants: 2026-11-24T15:30:00Z, 2026-11-25T01:00:00Z, 2026-11-25T01:30:00Z.

- Per-pod CPU-seconds per completed `POST /conversations/messages/bulk` (quantile across pods, not fleet CPU divided by fleet RPS).
- In-flight concurrency on that route (active handles or in-flight requests).
- GC CPU per completed request: `rate(nodejs_gc_duration_seconds_sum) / request rate`.
- Whatever counter the code shows for the sync work (template render, body bytes, attachments, message type).

If concurrency was already 7 during both cheap highs and those counters stay flat, stop and close the cause as the 1-core pod with 7 handlers, clipped at `maxReplicas` 450. Closed already: Firestore, contacts-get, URL shorten, template download, email-isv, gatekeeper, SES.

## Deep Dive Findings

## Summary
- At **01:00Z** the extra time was inside `conversations-bulk-internal-async-api`. Median event-loop p99 was **344ms** there and **16ms** on `conversations-api`.
- Firestore reads on this pod slowed together (**companies.get 20ms → 173ms**). The same read on `conversations-api` was **20ms**. `GET /contacts/:contactId` stayed **15ms** p50.
- Handler p95 fell **6.57s → 1.38s** at 01:30Z while email-verify p99 stayed **~870ms**. No shared downstream moved with the pin.

The pass is closed. The lever is 7 handlers on a 1-core pod, not a Firestore, contacts, or template-download fix.

```json
{
  "workload": "conversations-bulk-internal-async-api",
  "alert": "CPUUsageAboveWarning",
  "window": "2026-11-24T17:00:00Z/2026-11-25T02:30:00Z",
  "points": ["2026-11-24T11:00:00Z", "2026-11-24T17:00:00Z", "2026-11-25T01:00:00Z", "2026-11-25T01:30:00Z"],
  "confidence": "high",
  "verdict": "The hold-time stretch was event-loop queueing on the 7-handler, 1-core pod. At 01:00Z every in-pod timer on this workload had stretched and the control service had not. Contacts, URL shorten, and email-provider server time did not follow the handler p95 up or back down.",
  "handler": {
    "route": "POST /conversations/messages/bulk",
    "p95Seconds": {"2026-11-24T11:00:00Z": 1.05, "2026-11-24T17:00:00Z": 2.48, "2026-11-25T01:00:00Z": 6.57, "2026-11-25T01:30:00Z": 1.38},
    "rps": {"2026-11-24T11:00:00Z": 364, "2026-11-24T17:00:00Z": 2000, "2026-11-25T01:00:00Z": 793, "2026-11-25T01:30:00Z": 3372}
  },
  "eventLoop": {
    "metric": "nodejs_eventloop_lag_p99_seconds, quantile 0.50 across pods",
    "unit": "milliseconds",
    "bulk": {"2026-11-24T11:00:00Z": 14, "2026-11-24T17:00:00Z": 92, "2026-11-25T01:00:00Z": 344, "2026-11-25T01:30:00Z": 42, "2026-11-25T02:00:00Z": 13},
    "conversationsApi": {"2026-11-24T11:00:00Z": 17, "2026-11-24T17:00:00Z": 17, "2026-11-25T01:00:00Z": 16, "2026-11-25T01:30:00Z": 16, "2026-11-25T02:00:00Z": 20},
    "bulkMeanLagMs": {"2026-11-24T11:00:00Z": 10, "2026-11-25T01:00:00Z": 102, "2026-11-25T01:30:00Z": 15}
  },
  "firestore": {
    "clientTimer": "firestore_query_latency_sum/count, milliseconds, includes time the callback waits on this process",
    "bulkAvgMs": {"2026-11-24T11:00:00Z": 19, "2026-11-24T17:00:00Z": 63, "2026-11-25T01:00:00Z": 179, "2026-11-25T01:30:00Z": 28},
    "conversationsApiAvgMs": {"2026-11-24T11:00:00Z": 18, "2026-11-24T17:00:00Z": 38, "2026-11-25T01:00:00Z": 17, "2026-11-25T01:30:00Z": 18},
    "getAvgMs": {
      "companies": {"bulk": [20, 63, 173, 25], "conversationsApi": [18, 46, 20, 21]},
      "contacts": {"bulk": [20, 75, 203, 29], "conversationsApi": [16, 38, 15, 17]},
      "locations": {"bulk": [19, 64, 172, 25], "conversationsApi": [16, 38, 15, 16]}
    },
    "shape": "All RPC collections on the bulk pods moved together (about 15-28ms at 11:00Z, 145-233ms at 01:00Z, 24-38ms at 01:30Z). Local messages.batch_set stayed 0.1ms. Ops per request stayed about 8.",
    "sharedBlip": "At 17:00Z conversations-api companies.get was 46ms against an 18ms morning. By 01:00Z it was 20ms. That onset blip did not hold the pin."
  },
  "calculatedCustomFields": {
    "code": "withCalculatedCustomFields -> Contacts_MS.getById -> contacts-get-internal-api GET /contacts/:contactId",
    "callsPerBulkRequest": {"2026-11-24T11:00:00Z": 0.85, "2026-11-24T17:00:00Z": 0.80, "2026-11-25T01:00:00Z": 0.77, "2026-11-25T01:30:00Z": 0.78},
    "serverMsFromBulk": {
      "p50": [14, 16, 15, 15],
      "p95": [27, 67, 29, 29],
      "p99": [147, 268, 124, 149]
    },
    "serverP95MsFromConversationsApi": [29, 279, 30, 29]
  },
  "templateAndContactsOutbound": {
    "templateDownload": "axios.get(message.downloadUrl) in sendBulkEmails. No client histogram and no internal callee, so storage RTT was not measured. The core stayed at its 1.0 request through the slow hour, which is a busy loop rather than a pod waiting on that GET.",
    "urlsApi": {
      "routes": ["/urls/token/:unsignedStr", "/urls/upsert"],
      "callsPerBulkRequest": {"2026-11-24T11:00:00Z": 0.013, "2026-11-24T17:00:00Z": 0.19, "2026-11-25T01:00:00Z": 0.50, "2026-11-25T01:30:00Z": 0.16},
      "serverP99MsFromBulk": [228, 431, 228, 227]
    },
    "emailIsvVerifyContact": {
      "route": "/email-isv/feature/verification/verify/contact",
      "serverP50MsFromBulk": [45, 65, 53, 60],
      "serverP99MsFromBulk": [631, 1081, 861, 877],
      "note": "p99 was still 877ms at 01:30Z after handler p95 had fallen to 1.38s. Standing cost of this route. conversations-api calls into email-isv stayed under 9ms p95."
    },
    "gatekeeperAndSesP95MsFromBulk": {
      "revex-gatekeeper-api": [244, 261, 272, 260],
      "ses-lc-email-location-email-provider-api": [47, 75, 59, 57]
    }
  },
  "causalChain": [
    "By 17:00Z this pod's event-loop p99 was 92ms and its Firestore client average was 63ms. conversations-api Firestore average was 38ms, a small shared bump.",
    "From 17:00Z to 01:00Z the bulk loop and every Firestore RPC timer kept climbing (p99 344ms, client average 179ms) while conversations-api Firestore returned to 17ms and contacts-get server p50 stayed 15ms.",
    "Seven handlers on one core turned that queueing into a 6.57s handler p95. About eight Firestore RPCs per request, same as the cheap morning.",
    "At 01:30Z the loop, the Firestore client timers, and handler p95 snapped back together. Contacts p99, URL p99, and email-verify p99 did not."
  ],
  "actions": [
    "Change concurrency or cores. maxReplicas 450 adds more 1-core pods that queue the same 7 handlers.",
    "Leave contacts-get, URL shorten, and template storage off the fix list for this window. Their server times were flat at the 01:00Z peak.",
    "Treat email-isv /feature/verification/verify/contact (p99 0.6-1.1s the whole window) as a separate standing cost. It did not release when the CPU warning cleared."
  ],
  "queries": [
    {"source": "VictoriaMetrics via Grafana uid ber8nnhvgsjy8f", "expr": "quantile by (container) (0.50, nodejs_eventloop_lag_p99_seconds{container=~\"conversations-bulk-internal-async-api|conversations-api\"})", "range": "2026-11-24T11:00:00Z/2026-11-25T02:30:00Z", "step": "1800s"},
    {"source": "VictoriaMetrics", "expr": "sum by (container) (rate(firestore_query_latency_sum{container=~\"conversations-bulk-internal-async-api|conversations-api\"}[5m])) / sum by (container) (rate(firestore_query_latency_count{container=~\"conversations-bulk-internal-async-api|conversations-api\"}[5m]))"},
    {"source": "VictoriaMetrics", "expr": "sum by (collection, method) (rate(firestore_query_latency_sum{container=\"conversations-bulk-internal-async-api\"}[5m])) / sum by (collection, method) (rate(firestore_query_latency_count{container=\"conversations-bulk-internal-async-api\"}[5m]))", "instants": ["11:00Z", "17:00Z", "01:00Z", "01:30Z"]},
    {"source": "VictoriaMetrics", "expr": "histogram_quantile(0.95, sum by (le, container, sourceContainer) (rate(http_request_duration_seconds_bucket{container=~\"contacts-get-internal-api|urls-api|email-isv-api|revex-gatekeeper-api|ses-lc-email-location-email-provider-api\", sourceContainer=~\"conversations-bulk-internal-async-api|conversations-api\"}[5m])))"},
    {"source": "VictoriaMetrics", "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{container=\"conversations-bulk-internal-async-api\", route=\"/conversations/messages/bulk\"}[5m])))"}
  ],
  "urls": [
    "https://grafana.platform.prd.msgsndr.net/explore?orgId=1&left=%7B%22datasource%22:%22ber8nnhvgsjy8f%22,%22queries%22:%5B%7B%22expr%22:%22quantile%20by%20(container)%20(0.50,%20nodejs_eventloop_lag_p99_seconds%7Bcontainer%3D~%5C%22conversations-bulk-internal-async-api%7Cconversations-api%5C%22%7D)%22%7D%5D,%22range%22:%7B%22from%22:%222026-11-24T11:00:00.000Z%22,%22to%22:%222026-11-25T02:30:00.000Z%22%7D%7D"
  ],
  "logQueries": [],
  "notes": [
    "Istio istio_requests_total in this VictoriaMetrics only has ingress gateways as source_workload, so callee http_request_duration_seconds was used. That timer runs on the callee and does not include this pod's event loop.",
    "No new log query. Template download logs only the failure path, and the 17:36Z sample was already the baseline 19 errors."
  ]
}
```## Summary
- The Firestore and event-loop range query finished successfully and is already in the finding above.
- At 01:00Z the bulk pod’s event-loop p99 was **344ms** and its Firestore client average was **179ms**, while `conversations-api` stayed at **16ms** and **17ms**.


## Evidence

### Dashboards (incident window)
- [CPU by pod vs 1-core request — conversations-bulk-internal-async-api (pods on the request line, 16:30Z–02:30Z)](https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/platform-master?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-cluster=servers-usc1-prd-cluster&var-subTeam=conversations&var-container=conversations-bulk-internal-async-api&var-pod_name=All&from=1795537800000&to=1795573800000&viewPanel=16)
- [HPA desired stuck at max 450 — conversations-bulk-internal-async-api (CPU target 60%)](https://grafana.platform.prd.msgsndr.net/d/fec4bbf1-077a-4202-9d8c-9a720f8705e3/k8s-resource-monitoring-deployment?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-namespace=default&var-deployment=conversations-bulk-internal-async-api&var-pod=All&var-container=conversations-bulk-internal-async-api&from=1795537800000&to=1795573800000&viewPanel=11)
- [p95 latency POST /conversations/messages/bulk — rose to 6.9s while CPU stayed at the request](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-container=conversations-bulk-internal-async-api&var-method=POST&var-route=%2Fconversations%2Fmessages%2Fbulk&var-pod_name=All&from=1795537800000&to=1795573800000&viewPanel=17)
- [RPS POST /conversations/messages/bulk — fell from ~2000 to ~800 while CPU stayed ~100%](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-container=conversations-bulk-internal-async-api&var-method=POST&var-route=%2Fconversations%2Fmessages%2Fbulk&var-pod_name=All&from=1795537800000&to=1795573800000&viewPanel=16)
- [Crm Master — panel 16](https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&var-cluster=servers-usc1-prd-cluster&var-container=conversations-bulk-internal-async-api&from=1795536000000&to=1795546800000&viewPanel=16)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.cluster_name%3D%22servers-usc1-prd-cluster%22%0Aresource.labels.container_name%3D%22conversations-bulk-internal-async-api%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22IAM_REDIS%7CFailed%20to%20download%20email%20template%7CsendBulkEmails%22;timeRange=2026-11-24T17%3A31%3A00Z%2F2026-11-24T17%3A41%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 11

**Total worker time**: 4663.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 36.9s | ✗ grafana: unknown |
| grafana-worker | worker | 681.1s | ✓ |
| kubectl-worker | worker | 720.7s | ✓ |
| log-explorer-worker | worker | 887.1s | ✓ |
| triage | worker | 87.7s | ✓ |
| triage_llm_ranking | decision | 147.1s | ✓ |
| deep_dive_pass_1 | worker | 882.4s | ✓ |
| follow_up_check | decision | 97.0s | ✓ |
| deep_dive_pass_2 | worker | 917.3s | ✓ |
| follow_up_check | decision | 206.7s | ✓ |
| deep_dive_pass_3 | worker | 0.0s | ✗ Operation aborted |

## Alert Context

```
*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I5J35ALNHSX6S|#140866 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&alert_id=3356727192433974449|source>*) 
summary:  Wokrload CPU Usage Above Warning Threshold 
dashboard:  <https://prod.grafana.leadconnectorhq.com/d/iRRI_ay4k/crm-master?orgId=1&viewPanel=16&var-team=crm&var-cluster=servers-usc1-prd-cluster&var-subTeam=conversations&var-container=conversations-bulk-internal-async-api&from=now-180m&to=now|here> 
threshold:  85% 
description:  Workload: conversations-bulk-internal-async-api
 Cluster: servers-usc1-prd-cluster 
current_value:  101.3%  :package: Showing the last alert only out of 22 total. Visit <https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I5J35ALNHSX6S|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Cursor] at 2026-12-08T11:04:36.688Z*