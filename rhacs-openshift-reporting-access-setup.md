# Configure OpenShift Workload Identity for RHACS Reporting

Complete [RHACS Compliance Reporting Lab Setup on OpenShift](rhacs-openshift-reporting-lab-setup.md) first. This guide configures one service account on Cluster 1 to request and download compliance reports from Central A and Central B.

## 1. Create the OpenShift project and service account

Run on **Cluster 1**, where the reporting CronJob will run.

```bash
oc whoami --show-server
oc new-project rhacs-reporting
oc -n rhacs-reporting create serviceaccount report-collector
oc -n rhacs-reporting get serviceaccount report-collector
```

If the project or service account already exists, reuse it. Get Cluster 1's issuer URL:

```bash
oc get --raw '/.well-known/openid-configuration' |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["issuer"])'
```

The service account subject is `system:serviceaccount:rhacs-reporting:report-collector`.

## 2. Create the permission set in RHACS

Repeat on **Central A and Central B**.

1. Open **Platform Configuration → Access Control → Permission sets → Create permission set**.
2. Name the set `Compliance Report Permissions`.
3. Set the following access levels and save.

   | RHACS resource | Access level |
   | --- | --- |
   | `Compliance` | **Read and Write** |
   | `Cluster` | **Read** |

The lab download endpoint required `Compliance` Read and Write. The report-generation request also required `Cluster` Read.

## 3. Create the RHACS role

Repeat on **Central A and Central B**.

1. Under **Access scopes**, create or select a scope covering the cluster included in that Central's report.
2. Under **Roles**, select **Create role** and name it `Compliance Report Collector`.
3. Select the `Compliance Report Permissions` permission set and the intended cluster scope. Save the role.

## 4. Assign the RHACS role through Machine Access

Repeat on **Central A and Central B**.

1. Open **Platform Configuration → Integrations → Machine access configuration**.
2. Find the entry for the **Cluster 1 issuer**. Edit it if it already exists. If it is absent, add a **Generic** configuration for that issuer. Preserve any entry for a different issuer.
3. Verify the expected audience. The lab used `central.stackrox.io`. Use that same audience in the CronJob's projected token.
4. Add the following rule and save.

   | Field | Value |
   | --- | --- |
   | Key | `sub` |
   | Value | `system:serviceaccount:rhacs-reporting:report-collector` |
   | Role | `Compliance Report Collector` |

This mapping grants the reporting permissions in RHACS. The CronJob uses the existing service account on Cluster 1 for both Centrals. The original lab validated a shared issuer. If Central B's cluster uses a different issuer, configure Central B to trust Cluster 1's issuer and verify a report download in that environment.

[Red Hat RHACS documentation on roles, permission sets, and short-lived access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access)

## 5. Verify the configuration

- On each Central, confirm the role shows the intended cluster scope and both permission levels.
- Under Machine Access, confirm the exact issuer and `sub` rule.
- In the CronJob on Cluster 1, set `serviceAccountName: report-collector` and project a short-lived token with the matching audience.
- Run a test Job to generate and download one report from each Central. Use the same collector identity for generation and download.
