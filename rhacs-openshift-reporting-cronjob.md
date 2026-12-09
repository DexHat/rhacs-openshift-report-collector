# Run the RHACS Compliance Reporting CronJob

This guide runs one OpenShift Job on **Cluster 1** to generate and download compliance reports from **Central A** and **Central B**. The Job authenticates to both Centrals as `rhacs-reporting/report-collector` using a short-lived OpenShift service account token.

The demo produces **one ZIP per Central**, each containing a compliance CSV.

## Prerequisites

1. Complete the [lab setup](rhacs-openshift-reporting-lab-setup.md). Verify that each Central can generate a compliance report for its registered cluster.
2. Complete the [access setup](rhacs-openshift-reporting-access-setup.md). Verify that both Centrals map the Cluster 1 service account to the `Compliance Report Collector` role.
3. Connect `oc` to **Cluster 1** and check the API server:

   ```bash
   oc whoami --show-server
   ```

## 1. Configure the CronJob manifest

Open [rhacs-report-both-centrals.yaml](rhacs-report-both-centrals.yaml) and fill in these four values:

| Setting | Value |
| --- | --- |
| `CENTRAL_A` | Central A base URL, including `https://` |
| `SCHEDULE_A` | Central A compliance scan schedule UUID |
| `CENTRAL_B` | Central B base URL, including `https://` |
| `SCHEDULE_B` | Central B compliance scan schedule UUID |

Get each schedule UUID from **Compliance → OpenShift Schedules** by opening the schedule and copying the UUID from the page URL.

The manifest creates a suspended CronJob named `rhacs-report-both-centrals` and a persistent volume claim named `rhacs-report-downloads`. The PVC uses the cluster’s default StorageClass and is mounted at `/reports`. Leave `suspend: true` for the manual demo.

The manifest uses HTTPS certificate verification. If either Central route uses a private CA, mount its trusted CA bundle in the collector container and set `SSL_CERT_FILE` to the bundle path.

## 2. Apply the manifest and run a one-time Job

From Cluster 1:

```bash
oc apply -f rhacs-report-both-centrals.yaml

JOB="rhacs-report-both-$(date +%s)"
oc -n rhacs-reporting create job "$JOB" \
  --from=cronjob/rhacs-report-both-centrals &&
oc -n rhacs-reporting wait --for=condition=complete "job/$JOB" \
  --timeout=5m &&
oc -n rhacs-reporting logs "job/$JOB" -c collect-reports
```

The Job submits a report request to each Central, checks report history until both reports are ready, and downloads them as the same service account. Run one demo Job at a time for these schedules. The collector matches reports by requester and submission time.

A successful run shows:

```text
central-a: SUBMITTED
central-b: SUBMITTED
central-a: DOWNLOADED /reports/central-a-<report-job-id>.zip
central-b: DOWNLOADED /reports/central-b-<report-job-id>.zip
```

The download order can vary. Each `DOWNLOADED` line confirms that the Job saved a ZIP to the PVC and found a CSV inside it.

## 3. Save the CSVs to your workstation

Copy the UUID from each `DOWNLOADED` filename. For example, in `central-a-<report-job-id>.zip`, copy only `<report-job-id>`. Use the report job UUID for the download.

Run the following in a Bash or Zsh terminal with `oc` connected to **Cluster 1**. Set the two Central URLs and the two report job IDs:


```bash
# Example values from the lab
# CENTRAL_A='https://central-rhacs-operator.apps.rosa.ally-cluster1.o2jz.p3.openshiftapps.com'
# CENTRAL_B='https://central-stackrox.apps.rosa.ally-cluster2.6wj6.p3.openshiftapps.com'
# REPORT_ID_A='f7cb0f7d-77f0-4d5d-b974-04dcce44d4d8'
# REPORT_ID_B='96dfbe42-d65c-4080-b243-fc4d6aff3c92'

CENTRAL_A='https://<central-a-hostname>'
CENTRAL_B='https://<central-b-hostname>'
REPORT_ID_A='<report-job-id-from-central-a-log>'
REPORT_ID_B='<report-job-id-from-central-b-log>'

OUT="$HOME/Downloads/rhacs-reports"
mkdir -p "$OUT"

download_report() {
  local central="$1" report_id="$2" name="$3" token
  local archive="$OUT/$name-$report_id.zip"

  token=$(oc -n rhacs-reporting create token report-collector \
    --audience=central.stackrox.io --duration=10m) || return 1

  printf 'Authorization: Bearer %s\n' "$token" |
    curl -kfsS -H @- \
      "${central%/}/v2/compliance/scan/configurations/reports/download?id=$report_id" \
      -o "$archive" &&
    unzip -o "$archive" -d "$OUT/$name-$report_id"
}

download_report "$CENTRAL_A" "$REPORT_ID_A" central-a
download_report "$CENTRAL_B" "$REPORT_ID_B" central-b

```

Open **Downloads → rhacs-reports**. In each extracted report folder,
open the CSV and verify that it contains the expected cluster names
and compliance results for that Central.

The `-k` flag skips TLS certificate verification and is intended only
for the isolated lab. For normal use, remove `-k`. If the Central
routes use a private CA, replace `-k` with
`--cacert /path/to/ca-bundle.pem` and use the actual path to the trusted
PEM bundle.



## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The Central hostname does not resolve | Check the base URL in the manifest and verify that the collector pod can resolve the route. |
| Central returns `401` | Check the token issuer, audience, expiration, and whether Central can reach the issuer’s discovery and signing-key endpoints. |
| Central returns `403` for `Compliance` or `Cluster` | Verify the service account’s `sub` mapping, RHACS access scope, and permissions on the Central returning the error. The lab used **Compliance → Read and Write** and **Cluster → Read**. |
| Central returns `403` for a specific report ID | Use the report generated by `report-collector` and download it with the same service account. |
| **Report ready for download** is greyed out in the console | Check the requester. In the lab, the browser user could see the report job, and the collector identity could download it through the API. |
| TLS certificate verification fails | Check certificate trust for that Central’s route. The original lab used a temporary TLS bypass. This manifest uses certificate verification. |
| The Job times out waiting for a report | Check **All report jobs** on the affected Central. Verify that the selected schedule has scan results and that the report request completed. |

## Demo outcome

One Job on Cluster 1 generated and downloaded reports from both RHACS Centrals using the same OpenShift service account. The original lab validated the workflow with a **shared OIDC issuer**. For Ally’s environment, test the collector against the third Central and verify trust explicitly wherever the Centrals use distinct issuers. The demo produces separate report ZIPs. Combining their CSVs is a separate step.

[Red Hat API reference for compliance report generation and history](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/api_reference/compliance-scan-configuration-service)
