# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-28-54871021
**Workload**: conversations-elastic-upstream-events-sub
**Container**: conversations-elastic-upstream-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-28T15:26:33.255Z
**Status**: delivering

## Root Cause

**Summary**: The supplied audit and metric evidence independently support deployment-triggered consumer capacity loss: Jenkins scaled conversations-elastic-upstream-sync-worker from 29 replicas to one, controller deletions reduced processing capacity, and steady incoming traffic accumulated in the subscription. Autoscaling restored capacity and the backlog drained. Inspect the deployment pipeline step that forced one replica and preserve consumer capacity during rollouts; its implementation and intent remain unresolved.
**Confidence**: high
**Category**: deployment_triggered_consumer_capacity_loss

## Triage

**Primary Anomaly**: none
**Details**: Temporary consumer capacity loss is the primary anomaly, which the available categories do not represent. Desired replicas fell from 29 to 1 at 20:44 IST; ready pods subsequently fell to 1, acknowledgements dropped to 11,894/min, and backlog peaked at 462,924. Replica recovery to 30 accompanied drainage below 10,000 by 20:57 IST. The reported 222,785 backlog matches subscription metrics. Zero recorded restarts does not exclude pod removal. Retry involvement is possible, but nack_requests was identified as a cumulative-count gauge, so 2,212 cannot be treated as nacks/min. Historical candidate inv-2026-09-02-100aef17 partially matches the pod-collapse pattern; its infrastructure trigger is not established here.
**Anomalous**: Yes
**Deep Dive Direction**: Trace the desired-replica reduction at 20:44 IST using deployment scale audit records, HPA/KEDA decisions, GitOps or rollout activity, and pod termination events. Determine which actor requested one replica and why, then align that action with ready-pod loss and acknowledgement decline. Check cross-container infrastructure telemetry before attributing the event to the historical GKE failure pattern. Obtain topic publish throughput to separate ingress effects, and resolve nack metric semantics before quantifying retry amplification.

## Cross-Validation

**Confidence**: high

| Source | Finding | Agrees |
|--------|---------|--------|
| Kubernetes audit logs | At 20:43:13 IST, Jenkins successfully requested one replica immediately after a Helm update. ReplicaSet-controller pod deletions followed, establishing the capacity-loss trigger. | ✓ |
| Deployment and Pub/Sub metrics | Desired replicas fell from 29 to 1, acknowledgements declined to 11,894/min, and backlog peaked at 462,924. Replica recovery to 30 accompanied drainage below 10,000 by 20:57 IST. | ✓ |
| Topic publish metrics | Publishing averaged 100,478 messages/min before capacity loss and 99,297/min during it, contradicting an ingress surge as the initiating cause. | ✓ |
| Application logs and infrastructure metrics | No target-worker ERROR spike, correlated fleet-wide infrastructure-error burst, or Node Ready=false/unknown increase supported the alternative infrastructure-failure hypothesis within the checked windows. | ✓ |

### Discrepancies
- Jenkins initiated the scale-down, but why its pipeline forced one replica remains unverified; build 1721 console access required authentication.
- Layer 1 incorrectly labeled nack_requests as nacks/minute. Its cumulative-count GAUGE semantics prevent that interpretation; the incident delivery/ack ratio of 1.008 does not support sustained large retry amplification.
- Zero recorded restarts and an unchanged image digest do not exclude rollout-driven pod removal; audit records confirm a new ReplicaSet and controller deletions.
- Live kubectl verification was blocked. The supplied GCP Log Explorer URL was unverified; log evidence came from ClickHouse.
- Delivery-attempt fields were absent, so missing retry markers cannot exclude retries. Dependency warnings peaked during drainage and do not establish the initiating cause.

## Deep Dive Findings

{
  "workload": "conversations-elastic-upstream-events-sub",
  "consumer": "conversations-elastic-upstream-sync-worker",
  "cluster": "gke-workers-usc1-prd",
  "date": "2026-12-28",
  "timezone": "Asia/Kolkata",
  "rootCause": {
    "category": "deployment_triggered_consumer_capacity_loss",
    "confidence": "high",
    "summary": "Jenkins explicitly scaled the deployment from 29 replicas to one immediately after a Helm update. Controller-driven pod deletion reduced consumer throughput while incoming traffic remained steady, causing the backlog.",
    "actor": "jenkins-agent-prod@highlevel-backend.iam.gserviceaccount.com",
    "action": "io.k8s.apps.v1.deployments.scale.patch",
    "requestedReplicas": 1,
    "timestamp": "2026-12-28T20:43:13.151+05:30",
    "why": "The request occurred during Jenkins deployment activity, two seconds after Helm patched the deployment. The pipeline's reason for explicitly forcing one replica remains unverified: Jenkins console access returned Authentication required.",
    "associatedBuildUrl": "https://jenkins.platform.prd.msgsndr.net/job/production/job/crm/job/crm-conversations-workers/1721/"
  },
  "evidenceLogs": [
    {
      "timestamp": "2026-12-28T20:43:11.130+05:30",
      "source": "prod_logs.gcp_audit_logs",
      "finding": "Jenkins service account patched the deployment using Helm/4.1.0; the response retained 29 replicas."
    },
    {
      "timestamp": "2026-12-28T20:43:13.151+05:30",
      "source": "prod_logs.gcp_audit_logs",
      "finding": "The same service account used kubectl/v1.35.0 to patch /scale with spec.replicas=1. Status code 0; response replicas=1. Cluster labels confirm gke-workers-usc1-prd."
    },
    {
      "timestamp": "2026-12-28T20:43:13.444+05:30",
      "source": "prod_logs.gcp_audit_logs",
      "finding": "ReplicaSet controller began deleting pods. Through 20:43:18.942 IST, it requested deletion of 37 distinct pods across the rollout, with 120-second grace periods."
    },
    {
      "timestamp": "2026-12-28T20:46:36.836+05:30",
      "source": "prod_logs.gcp_audit_logs",
      "finding": "system:vpa-recommender, using the kuba-horizontal-pod-autoscaler user agent, requested two replicas; subsequent successful requests raised replicas to 4, 8, 16 and finally 30 at 20:49:12.276 IST."
    }
  ],
  "causalValidation": {
    "replicas": "Fresh deployment metrics show desired and ready replicas at one by 20:44 IST. HPA desired replicas remained 29 until recovery; its configured minimum was two and maximum 30. The request for one came from Jenkins, not an HPA scale-down.",
    "acknowledgements": "Acknowledgements fell from approximately 101,096/min during 20:35–20:43 IST to 11,894/min at 20:48 IST.",
    "recovery": "Desired replicas recovered to 30 by 20:50 IST. Ready replicas reached 28 at 20:51, 29 at 20:52 and 30 at 20:55. Acknowledgements peaked at 258,323/min at 20:54.",
    "backlog": "Supplied triage metrics recorded a 462,924 peak and drainage below 10,000 by 20:57 IST.",
    "rollout": "Audit records show a new ReplicaSet, 84f77fdf47, replacing 644f6c67dd. An unchanged image digest does not exclude a deployment rollout."
  },
  "ingressAndRetries": {
    "topic": "conversations-elastic-upstream-events",
    "publishMessagesPerMinute": {
      "baselineMean_20_35_to_20_43": 100478,
      "capacityLossMean_20_44_to_20_49": 99297,
      "laterPeak_20_53": 139827
    },
    "interpretation": "Ingress decreased approximately 1.2% during initial capacity loss. A later moderate increase added load but did not initiate the backlog.",
    "nackMetric": {
      "type": "pubsub.googleapis.com/subscription/nack_requests",
      "verifiedMetricKind": "GAUGE",
      "descriptor": "Cumulative count of messages that were nacked. Repeated nacks of one message are counted repeatedly.",
      "observedPeak": 2212,
      "limitation": "The descriptor does not specify the effective accumulation/reset window. The plateau and subsequent decrease cannot be interpreted as 2,212 nacks/minute or summed into an incident total."
    },
    "retryAmplification": "Not quantified. There were 2,063 expired acknowledgement deadlines across minute buckets ending 20:44–20:49 IST. Across 20:44–20:57, deliveries totalled 1,567,882 versus 1,555,470 acknowledgements, a ratio of 1.008. This does not support a sustained large retry storm; short-minute ratios also reflect processing lag."
  },
  "infrastructureCrossCheck": {
    "window": "20:39–20:49 IST",
    "findings": [
      "Worker-cluster ERROR histograms showed zero errors for the alerting consumer.",
      "Selected infrastructure-error patterns affected only 0–4 workloads per minute, without a correlated fleet-wide burst.",
      "Node Ready=false and Ready=unknown counts were zero throughout 20:41–20:48 IST.",
      "Direct Jenkins scale and controller deletion records explain this workload's capacity loss; the historical GKE-failure attribution is unsupported."
    ],
    "scope": "These checks do not establish that every cluster component was healthy."
  },
  "logQueriesUsed": [
    {
      "purpose": "Identify scale actor and recovery",
      "sql": "SELECT timestamp,resource_labels,principal_email,method_name,status_code,JSONExtractRaw(toJSONString(payload),'request','spec','replicas') replicas FROM prod_logs.gcp_audit_logs WHERE timestamp >= '2026-12-28 15:12:00' AND timestamp < '2026-12-28 15:20:00' AND resource_name='apps/v1/namespaces/default/deployments/conversations-elastic-upstream-sync-worker/scale' ORDER BY timestamp LIMIT 20"
    },
    {
      "purpose": "Confirm controller-driven pod deletion",
      "sql": "SELECT min(timestamp),max(timestamp),count(),uniqExact(resource_name),JSONExtractRaw(toJSONString(payload),'response','metadata','deletionGracePeriodSeconds') grace FROM prod_logs.gcp_audit_logs WHERE timestamp >= '2026-12-28 15:12:00' AND timestamp < '2026-12-28 15:18:00' AND resource_name LIKE 'core/v1/namespaces/default/pods/conversations-elastic-upstream-sync-worker-%' AND method_name='io.k8s.core.v1.pods.delete' AND principal_email='system:serviceaccount:kube-system:replicaset-controller' GROUP BY grace"
    },
    {
      "purpose": "Cross-container infrastructure histogram",
      "sql": "SELECT toStartOfMinute(timestamp) minute,count() errors,uniqExact(deployment_name) workloads,countIf(deployment_name='conversations-elastic-upstream-sync-worker') target_errors,countIf(match(log,'ECONNREFUSED|DEADLINE_EXCEEDED|UNAVAILABLE|connection reset|OOMKilled|NodeNotReady')) infra_errors,uniqExactIf(deployment_name,match(log,'ECONNREFUSED|DEADLINE_EXCEEDED|UNAVAILABLE|connection reset|OOMKilled|NodeNotReady')) infra_workloads FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-28 15:09:00' AND timestamp < '2026-12-28 15:19:00' AND lower(log_level) IN ('error','fatal','critical') GROUP BY minute ORDER BY minute"
    }
  ],
  "logExplorerUrls": [],
  "accessAndLimitations": [
    "Queried ClickHouse and metrics through the existing authenticated Grafana session; verified the nack descriptor directly through Cloud Monitoring using local gcloud authentication.",
    "Production evidence came from ClickHouse; no verified GCP Log Explorer URL is provided.",
    "Live kubectl remained blocked by connection resets to 10.110.64.2:443.",
    "Parallel subagent startup failed; independent checks were executed directly.",
    "The actor and causal scale-down are confirmed. The pipeline implementation and intent behind forcing one replica remain unresolved."
  ],
  "recommendedNextAction": "Inspect build 1721's deployment/shared-library step that issued the one-replica scale request, and review preserving existing consumer capacity during rollouts.",
  "productionChangesMade": false,
  "messagesPosted": false
}

## Evidence

### Dashboards (incident window)
- [Backlog — conversations-elastic-upstream-events-sub: 462,924 peak, then drainage](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=conversations-elastic-upstream-events-sub&from=1798469700000&to=1798472400000&viewPanel=1)
- [Acknowledgements — conversations-elastic-upstream-events-sub: throughput drop and recovery](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=conversations-elastic-upstream-events-sub&from=1798469700000&to=1798472400000&viewPanel=3)
- [Nacks — conversations-elastic-upstream-events-sub: retry burst](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=conversations-elastic-upstream-events-sub&from=1798469700000&to=1798472400000&viewPanel=6)
- [Replicas — conversations-elastic-upstream-sync-worker: desired count fell from 29 to 1](https://grafana.platform.prd.msgsndr.net/d/fec4bbf1-077a-4202-9d8c-9a720f8705e3?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=gke-workers-usc1-prd&var-namespace=default&var-deployment=conversations-elastic-upstream-sync-worker&from=1798469700000&to=1798472400000&viewPanel=53)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-elastic-upstream-sync-worker%22%0Aseverity%3DWARNING%0AjsonPayload.message%3D~%22REDIS_SLOW_QUERY_DETECTED%7CFIRESTORE_SLOW_QUERY_DETECTED%22;timeRange=2026-12-28T15%3A19%3A00Z%2F2026-12-28T15%3A29%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 1
**Worker calls**: 9

**Total worker time**: 954.8s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.1s | ✓ |
| grafana-worker | worker | 232.8s | ✓ |
| kubectl-worker | worker | 113.6s | ✓ |
| log-explorer-worker | worker | 203.1s | ✓ |
| triage | worker | 16.0s | ✓ |
| triage_llm_ranking | decision | 41.2s | ✓ |
| deep_dive_pass_1 | worker | 312.5s | ✓ |
| follow_up_check | decision | 10.4s | ✓ |
| cross_validation | worker | 22.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8YEBDS7MKTLR|#145592 Pubsub Unacked Messages above 10k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a869c751-a88d-4f06-b984-c4413e22edc3/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: conversations-elastic-upstream-events-sub Unacked Messages: 222785 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-events-sub?project=highlevel-backend> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8YEBDS7MKTLR|#145592 Pubsub Unacked Messages above 10k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a869c751-a88d-4f06-b984-c4413e22edc3/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: conversations-elastic-upstream-events-sub Unacked Messages: 222785 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-28T15:42:05.789Z*