# Configure OpenShift Workload Identity for RHACS Reporting

Complete [RHACS Compliance Reporting Lab Setup on OpenShift](rhacs-openshift-reporting-lab-setup.md) first. This guide configures one service account on Cluster 1 to request and download compliance reports from Central A and Central B.

## 1. Create the OpenShift project and service account

Run these commands on **Cluster 1**, where the reporting CronJob runs. Both Centrals use the identity of this single service account. Create the project and service account only on Cluster 1.

```bash
oc whoami --show-server
oc new-project rhacs-reporting
oc -n rhacs-reporting create serviceaccount report-collector
oc -n rhacs-reporting get serviceaccount report-collector
```

If the project or service account already exists, reuse it and skip the corresponding create command.

Get **Cluster 1's issuer URL**:

```bash
oc get --raw '/.well-known/openid-configuration' |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["issuer"])'
```

Record this URL for the Machine Access configuration on both Centrals. The service account's `sub` claim is `system:serviceaccount:rhacs-reporting:report-collector`.

## 2. Create or verify the RHACS permission set

Complete this step separately on **Central A and Central B**. Each Central uses its own RHACS permission set.

1. Open **Platform Configuration → Access Control → Permission sets**.
2. Open `Compliance Report Permissions` if it already exists. Otherwise, select **Create permission set** and create it with that name.
3. Verify or configure the following access levels.

   | RHACS resource | Access level |
   | --- | --- |
   | `Compliance` | **Read and Write** |
   | `Cluster` | **Read** |

In the lab, the download endpoint required `Compliance` Read and Write, and the report-generation request also required `Cluster` Read.

## 3. Create or verify the RHACS role

Complete this step separately on **Central A and Central B**. Each Central must have a local `Compliance Report Collector` role, even though both Centrals use the same OpenShift service account.

1. Under **Access scopes**, create or select a scope covering the clusters included in that Central's report.
2. Under **Roles**, open `Compliance Report Collector` if it already exists. Otherwise, select **Create role** and create it with that name.
3. Verify that the role uses the local `Compliance Report Permissions` permission set and the intended cluster scope. Save any changes.

## 4. Assign the local RHACS role through Machine Access

Complete this step on **Central A and Central B**. Both Machine Access configurations must accept tokens issued by **Cluster 1** for the same service account.

1. Open **Platform Configuration → Integrations → Machine access configuration**.
2. Find the entry whose issuer URL exactly matches **Cluster 1's issuer URL** from step 1. On Central B, check whether the existing entry already has that URL.
   - If a matching entry exists, reuse it and verify its audience and rules.
   - If a matching entry is absent, add a **Generic** configuration for Cluster 1's issuer. Preserve any existing configuration for a different issuer.
3. Verify the expected audience. The lab used `central.stackrox.io`. Use the same audience in the CronJob's projected token.
4. Verify or add the following rule on each Central and save any changes.

   | Field | Value |
   | --- | --- |
   | Key | `sub` |
   | Value | `system:serviceaccount:rhacs-reporting:report-collector` |
   | Role | `Compliance Report Collector` on that Central |

The lab used two clusters with a shared issuer and verified that the Cluster 1 CronJob could download a report from both Centrals. If Cluster 2 uses a different issuer, configure Central B to also trust Cluster 1's issuer, then verify a report download using the Cluster 1 CronJob.

[Red Hat RHACS documentation on roles, permission sets, and short-lived access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access)

## 5. Verify the configuration

- On each Central, confirm that the local role has the intended cluster scope, `Compliance` Read and Write, and `Cluster` Read.
- Under **Machine access configuration** on each Central, confirm Cluster 1's exact issuer URL, the matching audience, and the `sub` rule that maps to the local role.
- In the CronJob on Cluster 1, set `serviceAccountName: report-collector` and project a short-lived token with the matching audience.
- Run a test Job from the Cluster 1 CronJob. Confirm that it generates and downloads one report from each Central using the same collector identity.
