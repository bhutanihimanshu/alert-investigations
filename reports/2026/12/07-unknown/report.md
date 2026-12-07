# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-07-6fbec813
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T17:03:00.938Z
**Status**: delivering

## Root Cause

**Summary**: A genuine delivery-age breach affected a small outstanding-message population. Two lease expirations occurred, but their causal connection is unproven. No root cause meets the two-independent-source requirement. Correlate incident-window message IDs, delivery attempts, processing durations, and pod events before assigning a cause.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Confirmed delivery-age anomaly, outside the listed categories: Outlook subscription age exceeded 900s during 22:17–22:25 IST on December 7, peaking at 1391s, with at most 7 undelivered messages. Acknowledgements continued; 201 nack requests suggest retries warrant investigation but do not establish a poison message. Age was zero at the reported 22:33 IST alert minute; a rolling freshness SLO can fire after recovery. No historical candidate establishes a matching RCA.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: investigate the small delayed-message population for prolonged processing, lease expiry, and transient retries. Root cause remains undetermined; the 201-nack total is unverified.

Need production ClickStack logs for December 7, 21:55–22:35 IST, correlated by messageId and deliveryAttempt; pod events around 22:13 and 22:23 IST; and the incident-time worker revision plus deployed freshness rule and evaluation history.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring, Layer 1 | Age exceeded 900s during December 7, 22:17–22:25 IST, peaking at 1391s. Peak undelivered count was 7; acknowledgements continued. Supports a small delayed-message population, not a broad processing outage. | ✓ |
| Cloud Monitoring, deep dive | Reconfirmed the age peak and identified lease expirations at 22:13 and 22:23 IST. These do not identify affected messages or establish why processing was delayed. | ✓ |
| Application logs | Unavailable due to access failures. No message-level evidence confirms retries, prolonged processing, or upstream errors. | ✗ |
| Kubernetes and Grafana | Access failed; pod health, deployment timing, and the deployed freshness-rule evaluation remain unverified. | ✗ |

### Discrepancies
- The claimed 201 nacks sums GAUGE samples and is not a valid nack-event count; it cannot support a retry-loop conclusion.
- Both metric passes use Cloud Monitoring and do not constitute independent-source confirmation of causality.
- Age was zero at the reported 22:33 IST alert minute. Rolling-window evaluation could explain this, but the deployed rule and evaluation history were not verified.
- Missing series and inaccessible logs do not establish zero dead-letter events, errors, restarts, or infrastructure impact.
- Falsification remains incomplete: continued acknowledgements weaken a sustained total-outage hypothesis, but message identities, lease history, and pod events are needed to distinguish slow processing, redelivery, and consumer disruption.

## Deep Dive Findings

{
  "status": "partial_blocked",
  "subscription": "conversations-providers-deliver-outlook-events",
  "rootCause": null,
  "confidence": "low",
  "findings": [
    {
      "finding": "The 201-nack claim is not a valid event count.",
      "verifiedThisPass": true,
      "details": "Cloud Monitoring defines nack_requests as a GAUGE described as a cumulative count. Its 84 returned samples sum to 201; this does not establish 201 nack events. The returned series is labeled delivery_type=pull. No samples were returned for the tested 22:15–22:20 IST window; absence is not zero."
    },
    {
      "finding": "Two ack-deadline expirations are confirmed.",
      "verifiedThisPass": true,
      "details": "The streaming_pull DELTA metric records one expiration at 22:13 IST and one at 22:23 IST on December 7. These establish lease expirations, but do not identify messages or prove pod crashes."
    },
    {
      "finding": "The delivery-age peak is independently confirmed.",
      "verifiedThisPass": true,
      "details": "Oldest unacked age peaked at 1391 seconds at 22:25 IST. Prior-pass evidence of at most seven undelivered messages and continuing acknowledgements remains consistent with a small delayed-message population; those two metrics were not remeasured this pass."
    }
  ],
  "accessChecks": [
    "No ClickStack connector or native browser tool was available.",
    "ClickStack /api/sources using the existing saved session timed out.",
    "Grafana /api/org and the Kubernetes worker-cluster API timed out.",
    "Outside-sandbox retries for all three services were rejected with 'approval request failed'.",
    "Both required parallel subagent launches failed because the executor could not load thread context."
  ],
  "logQueriesUsed": [],
  "logExplorerUrls": [],
  "evidenceLogs": [],
  "remainingUnknowns": [
    "Message IDs, deliveryAttempt sequences, SLOW_EVENT durations and upstream errors during December 7, 21:55–22:35 IST.",
    "Historical pod events around 22:13 and 22:23 IST and the incident-time worker revision.",
    "Deployed freshness-rule expression and evaluation history."
  ],
  "nextAction": "Retrieve production ClickStack logs for the incident window and correlate messageId and deliveryAttempt across transient-nack, mailbox-move and slow-processing records. Compare against the two confirmed lease expirations and historical pod events.",
  "productionChanges": false,
  "messagesPosted": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-providers-deliver-outlook%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22DELIVER_OUTLOOK_TRANSIENT_NACK%7Cconversations-providers-deliver-outlook-worker%22;timeRange=2026-12-07T16%3A30%3A00Z%2F2026-12-07T17%3A05%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 766.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.0s | ✗ grafana: unknown, slack: unknown |
| grafana-worker | worker | 72.6s | ✓ |
| kubectl-worker | worker | 75.9s | ✓ |
| log-explorer-worker | worker | 116.5s | ✓ |
| triage | worker | 22.9s | ✓ |
| triage_llm_ranking | decision | 33.7s | ✓ |
| deep_dive_pass_1 | worker | 101.4s | ✓ |
| follow_up_check | decision | 16.5s | ✓ |
| deep_dive_pass_2 | worker | 112.6s | ✓ |
| follow_up_check | decision | 14.6s | ✓ |
| deep_dive_pass_3 | worker | 139.8s | ✓ |
| cross_validation | worker | 23.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IJE9JBDH42ALH|#142384 ConversationsSLOOutboundMessageDeliveryFreshness_FastBurn>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=2052129667918922471&alert_id=14664837855734710306|source>*) summary: Conversations SLO — Outbound message delivery freshness — fast burn — conversations-providers-deliver-outlook-events threshold: 14.4% of windows over 15 min description: Messages on `conversations-providers-deliver-outlook-events` are sitting unacknowledged for over 15 minutes in more than 14.4% of 5-minute windows, across both the last 1h and the last 30m. Outbound messages on this provider are not reaching the provider API promptly. At this rate the 28-day freshness budget will be exhausted in ~47 hours. Current bad-window ratio: 16.67%. runbook_link: <http://platform.docs/alerts/pubsub-unacked-age/|here> current_value: 16.67% dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ffl3vou50r3swd/conversations-slo-v1?orgId=1&viewPanel=51&from=now-6h&to=now|here> slo_dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ffl3vou50r3swd/conversations-slo-v1?orgId=1&from=now-28d&to=now|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IJE9JBDH42ALH|#142384 ConversationsSLOOutboundMessageDeliveryFreshness_FastBurn>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=2052129667918922471&amp;alert_id=14664837855734710306|source>*) summary: Conversations SLO — Outbound message delivery freshness — fast burn — conversations-providers-deliver-outlook-events threshold: 14.4% of windows over 15 min description: Messages on `conversations-providers-deliver-outlook-events` are sitting unacknowledged for over 15 minutes in more than 14.4% of 5-minute windows, across both the last 1h and the last 30m. Outbound messages on this provider are not reaching the provider API promptly. At this rate the 28-day freshness budget will be exhausted in ~47 hours. Current bad-window ratio: 16.67%. runbook_link: <http://platform.docs/alerts/pubsub-unacked-age/|here> current_value: 16.67% dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ffl3vou50r3swd/conversations-slo-v1?orgId=1&amp;viewPanel=51&amp;from=now-6h&amp;to=now|here> slo_dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ffl3vou50r3swd/conversations-slo-v1?orgId=1&amp;from=now-28d&amp;to=now|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-07T23:50:22.735Z*