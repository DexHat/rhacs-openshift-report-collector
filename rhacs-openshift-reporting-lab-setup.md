## Prepare the lab from scratch

### 1. Plan the topology

| Component | Cluster 1 | Cluster 2 |
| --- | --- | --- |
| Platform | ROSA with Hosted Control Planes | ROSA with Hosted Control Planes |
| RHACS Central | Central A | Central B |
| RHACS secured cluster | Registers with Central A | Registers with Central B |
| OpenShift OIDC issuer | Issuer A | Issuer B |
| Report collector | Runs here and connects to both Centrals | No collector required |

Use two distinct ROSA OIDC configurations to validate that Central B can accept the collector’s token from Cluster 1 while Cluster 2 has its own issuer. The original lab used a shared issuer and validated report generation and download from both Centrals under that setup.

### 2. Provision both ROSA HCP clusters

1. Set up the AWS account, ROSA CLI, networking, and IAM prerequisites from the ROSA HCP installation guide. Decide which subnets and connectivity settings each cluster will use.
2. Create a separate OIDC configuration for each cluster. Record each configuration ID as it is returned.

   ```bash
   rosa create oidc-config --mode=auto --yes
   rosa create oidc-config --mode=auto --yes
   rosa list oidc-config
   ```

3. Follow the ROSA guide to create the required Operator roles for each OIDC configuration. Use a distinct Operator role prefix for each lab cluster.
4. Create the two HCP clusters. In each creation request, select that cluster’s OIDC configuration ID, Operator roles, and approved subnets.
5. Wait until both clusters are ready. Configure separate `oc` contexts so you can select the correct cluster before each installation or test.

[ROSA HCP installation guide](https://docs.aws.amazon.com/rosa/latest/userguide/getting-started-hcp.html)

### 3. Verify that the clusters have distinct issuers

Run these commands against **each** cluster and record the output:

```bash
oc whoami --show-server

oc get --raw '/.well-known/openid-configuration' |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["issuer"])'
```

For the distinct-issuer test, the issuer URLs must differ. Keep Cluster 1’s issuer URL for the Machine Access setup on both Centrals.

### 4. Install Central A and Central B

Repeat the following on **each** cluster:

1. In the OpenShift web console, install the **Red Hat Advanced Cluster Security for Kubernetes Operator** in `rhacs-operator`.
2. From the installed Operator, create a **Central** resource in the `stackrox` project. Enable an OpenShift route so the collector on Cluster 1 can reach both Centrals over HTTPS.
3. Wait for Central to become available. Open its route and verify that you can sign in.
4. Record each Central’s base URL. Ensure the collector can resolve and reach both routes and validate their certificates.

You should now have two independent RHACS consoles.

[Red Hat RHACS installation guide](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html-single/installing/index)

### 5. Register each cluster with its own Central

| Secure this cluster | Generate the registration secret from | Create the `SecuredCluster` resource on |
| --- | --- | --- |
| Cluster 1 | Central A | Cluster 1 |
| Cluster 2 | Central B | Cluster 2 |

1. In each RHACS console, generate and download a **cluster registration secret** for the cluster that will register with it.
2. Switch `oc` to the matching OpenShift cluster. Confirm the API server before applying that Central’s registration secret:

   ```bash
   oc whoami --show-server
   oc -n stackrox apply -f <registration-secret.yaml>
   ```

3. In the OpenShift web console, use the RHACS Operator to create a **SecuredCluster** resource in `stackrox`, the same namespace as Central. Give it a recognizable cluster name and configure its Central endpoint to reach the matching Central.
4. In each RHACS console, open **Platform Configuration → Clusters** and confirm the expected cluster is connected. Central A should show Cluster 1 and Central B should show Cluster 2.

[Red Hat guide to installing Central and Secured Cluster services](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html-single/installing/index)

### 6. Install the Compliance Operator and generate a test report

1. Install the **Red Hat Compliance Operator** from the OpenShift Operator catalog on both clusters. Verify that it is running and that your intended compliance profiles are available.
2. In **Central A → Compliance → OpenShift Schedules**, create a schedule that includes Cluster 1 and select a profile available on that cluster.
3. In **Central B**, create a schedule for Cluster 2. Use the same profile if you want comparable reports.
4. Run or wait for a scan on each Central. Verify that each schedule has usable results before requesting a report.
5. On each schedule, select **Actions → Generate download**. Under **All report jobs**, wait for the report to be ready, then download it and check that the CSV shows the expected cluster.
6. Record the **schedule UUID** from each schedule page URL. These are the values for `SCHEDULE_A` and `SCHEDULE_B` in the CronJob.

This manual check establishes that both Centrals can produce valid reports before workload authentication is introduced.

[Red Hat guide to managing OpenShift compliance in RHACS](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-compliance)

### 7. Continue with the reporting automation

The lab is ready for the service account and CronJob setup when all four checks pass:

- [ ] Both Centrals are available over HTTPS.
- [ ] Each Central shows its intended secured cluster connected.
- [ ] Each Central can generate a CSV containing the expected cluster.
- [ ] The base URLs, schedule UUIDs, and Cluster 1 issuer are recorded.

Next, create `rhacs-reporting/report-collector` on **Cluster 1**. Create the reporting permission set and role on **both Centrals**, then configure each Central’s **Machine Access** to accept the collector’s identity from **Cluster 1’s issuer**. Apply the suspended CronJob on Cluster 1 and trigger a one-time Job to verify both downloads.
