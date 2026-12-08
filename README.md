# Automate RHACS Compliance Reporting Across Two Centrals with OpenShift Workload Identity

## Demo objective

Run one OpenShift CronJob on **Cluster 1** that authenticates to **Central A** and **Central B** using a short-lived service account token. The Job generates a compliance report on each Central, waits for both reports, and saves two ZIP files containing CSVs.

| Component | Purpose |
| --- | --- |
| Cluster 1 | Runs the CronJob and issues its service account token |
| Central A | Provides the compliance report for Cluster 1 |
| Central B | Provides the compliance report for Cluster 2 |
| `rhacs-reporting/report-collector` | OpenShift service account used by the CronJob |
| `rhacs-report-downloads` | Persistent storage for the downloaded ZIP files |

The lab validated report generation and download from both Centrals with a **shared OIDC issuer**. The Machine Access instructions also cover a deployment with distinct issuers. That configuration still needs end-to-end validation in a separate-issuer environment.

## 1. Prepare a compliance schedule on each Central

1. Sign in to **Central A → Compliance → OpenShift Schedules**.
2. Open the schedule for Cluster 1 and verify that it has completed a compliance scan.
3. Record the Central’s base URL and the schedule UUID from the schedule page URL.
4. Repeat on **Central B** for Cluster 2.

| Value | Where to find it |
| --- | --- |
| `CENTRAL_A` and `CENTRAL_B` | Base URLs of the RHACS consoles, including `https://`. Omit `/main` and the trailing slash. |
| `SCHEDULE_A` and `SCHEDULE_B` | UUID in the URL of each scan schedule page. |
| `reportJobId` | Identifier returned in report history after a report is generated. Use this ID for downloads. |

[Red Hat documentation for OpenShift compliance schedules](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.9/html/operating/managing-compliance)

## 2. Create the OpenShift service account

Run these commands from the terminal connected to **Cluster 1**. If the project already exists, continue with the service account command.

```bash
oc whoami --show-server
oc new-project rhacs-reporting
oc -n rhacs-reporting create serviceaccount report-collector
```

Get the issuer that signs Cluster 1’s service account tokens:

```bash
oc get --raw '/.well-known/openid-configuration' |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["issuer"])'
```

Record the issuer exactly as printed. The collector’s token subject is:

```text
system:serviceaccount:rhacs-reporting:report-collector
```

## 3. Create the permission set and role on both Centrals

Perform these steps separately on **Central A** and **Central B**.

1. Open **Platform Configuration → Access Control → Permission sets → Create permission set**.
2. Name the permission set `Compliance Report Permissions` and configure the permissions used in the demo:

   | Resource | Access |
   | --- | --- |
   | `Compliance` | **Read and Write** |
   | `Cluster` | **Read** |

3. Go to **Access scopes** and create or select a scope covering the secured cluster in that Central’s report.
4. Go to **Roles → Create role**. Name it `Compliance Report Collector`, select the permission set and access scope, and save.

`Compliance` read-only access was insufficient for the report download endpoint in the lab. The report generation request also required `Cluster` read access.

## 4. Configure Machine Access on both Centrals

1. In the receiving Central, go to **Platform Configuration → Integrations → Machine access configuration**.
2. Look for the exact **Cluster 1 issuer** from step 2. If an entry already exists for that issuer, edit it. If the Central has a different issuer configured, keep that entry and add a **Generic** configuration for Cluster 1’s issuer.
3. Verify the expected audience in the configuration. The lab used `central.stackrox.io`. Use the same value in the CronJob’s projected token.
4. Add the rule below and save:

   | Field | Value |
   | --- | --- |
   | Key | `sub` |
   | Value | `system:serviceaccount:rhacs-reporting:report-collector` |
   | Role | `Compliance Report Collector` |

5. Repeat on the other Central. Each receiving Central must be able to reach the collector issuer’s discovery and signing-key endpoints when validating its tokens.

The CronJob runs on **Cluster 1**, so **both Centrals trust Cluster 1’s issuer** for this workflow. A second service account on Cluster 2 is unnecessary.

[Red Hat documentation for RHACS Machine Access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access)

## 5. Create the CronJob and persistent storage

Save this manifest as `rhacs-report-both-centrals.yaml`. Replace the four Central URL and schedule placeholders. The PVC uses the cluster’s default StorageClass. The CronJob stays suspended so you can trigger it manually during the demo.

Python uses normal HTTPS certificate verification. If the Central routes use a private CA, mount the trusted CA bundle in the container and set `SSL_CERT_FILE` to its mounted path.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: rhacs-report-downloads
  namespace: rhacs-reporting
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: rhacs-report-both-centrals
  namespace: rhacs-reporting
spec:
  schedule: "0 6 * * *"
  suspend: true
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 0
      activeDeadlineSeconds: 420
      template:
        spec:
          serviceAccountName: report-collector
          automountServiceAccountToken: false
          restartPolicy: Never
          containers:
            - name: collect-reports
              image: registry.access.redhat.com/ubi9/python-312:latest
              env:
                - name: CENTRAL_A
                  value: "https://<central-a-hostname>"
                - name: SCHEDULE_A
                  value: "<central-a-schedule-uuid>"
                - name: CENTRAL_B
                  value: "https://<central-b-hostname>"
                - name: SCHEDULE_B
                  value: "<central-b-schedule-uuid>"
              command: ["python3", "-u", "-c"]
              args:
                - |
                  import json
                  import os
                  import time
                  import zipfile
                  from datetime import datetime
                  from pathlib import Path
                  from urllib.error import HTTPError
                  from urllib.parse import urlencode
                  from urllib.request import Request, urlopen

                  centrals = {
                      "central-a": (os.environ["CENTRAL_A"], os.environ["SCHEDULE_A"]),
                      "central-b": (os.environ["CENTRAL_B"], os.environ["SCHEDULE_B"]),
                  }
                  api = "/v2/compliance/scan/configurations"
                  requester = "system:serviceaccount:rhacs-reporting:report-collector"
                  token_path = Path("/var/run/rhacs/token")

                  def request(central, path, payload=None):
                      headers = {
                          "Authorization": f"Bearer {token_path.read_text().strip()}"
                      }
                      body = None
                      if payload is not None:
                          headers["Content-Type"] = "application/json"
                          body = json.dumps(payload).encode()
                      req = Request(central.rstrip("/") + api + path, data=body, headers=headers)
                      try:
                          with urlopen(req, timeout=30) as response:
                              return response.read()
                      except HTTPError as error:
                          detail = error.read(1024).decode(errors="replace")
                          raise RuntimeError(f"{central}: HTTP {error.code}: {detail}") from error

                  def timestamp(value):
                      return datetime.fromisoformat(value.replace("Z", "+00:00"))

                  pending = {}
                  for name, (central, schedule) in centrals.items():
                      response = json.loads(request(central, "/reports/run", {
                          "scanConfigId": schedule,
                          "reportNotificationMethod": "DOWNLOAD",
                      }))
                      if response.get("runState") != "SUBMITTED":
                          raise SystemExit(f"{name}: submission failed: {response}")
                      pending[name] = timestamp(response["submittedAt"])
                      print(f"{name}: SUBMITTED")

                  deadline = time.monotonic() + 300
                  while pending and time.monotonic() < deadline:
                      for name, submitted in list(pending.items()):
                          central, schedule = centrals[name]
                          history = json.loads(request(central, f"/{schedule}/reports/history"))
                          for report in history["complianceReportSnapshots"]:
                              status = report["reportStatus"]
                              started = status.get("startedAt")
                              if (
                                  (report.get("user") or {}).get("name") != requester
                                  or status.get("reportNotificationMethod") != "DOWNLOAD"
                                  or not started
                                  or timestamp(started) < submitted
                                  or not report.get("isDownloadAvailable")
                              ):
                                  continue

                              report_id = report["reportJobId"]
                              destination = Path(f"/reports/{name}-{report_id}.zip")
                              temporary = destination.with_suffix(".part")
                              query = urlencode({"id": report_id})
                              temporary.write_bytes(request(central, f"/reports/download?{query}"))
                              with zipfile.ZipFile(temporary) as archive:
                                  if not any(f.lower().endswith(".csv") for f in archive.namelist()):
                                      raise SystemExit(f"{name}: downloaded ZIP contains no CSV")
                              temporary.rename(destination)
                              print(f"{name}: DOWNLOADED {destination}")
                              del pending[name]
                              break

                      if pending:
                          time.sleep(5)

                  if pending:
                      raise SystemExit(f"Timed out waiting for: {', '.join(pending)}")
              volumeMounts:
                - name: token
                  mountPath: /var/run/rhacs
                  readOnly: true
                - name: reports
                  mountPath: /reports
          volumes:
            - name: token
              projected:
                sources:
                  - serviceAccountToken:
                      audience: central.stackrox.io
                      expirationSeconds: 600
                      path: token
            - name: reports
              persistentVolumeClaim:
                claimName: rhacs-report-downloads
```

The script submits both requests before polling either Central. It matches the generated reports by requester and submission time, so run one demo Job at a time with this service account and these schedules.

[Red Hat API reference for generating and listing compliance reports](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/api_reference/compliance-scan-configuration-service)

## 6. Run the demo

From Cluster 1, apply the manifest and create a one-time Job:

```bash
oc apply -f rhacs-report-both-centrals.yaml

JOB="rhacs-report-both-$(date +%s)"
oc -n rhacs-reporting create job "$JOB" --from=cronjob/rhacs-report-both-centrals
oc -n rhacs-reporting logs -f "job/$JOB" \
  -c collect-reports --pod-running-timeout=120s
```

Expected output:

```text
central-a: SUBMITTED
central-b: SUBMITTED
central-a: DOWNLOADED /reports/central-a-<report-job-id>.zip
central-b: DOWNLOADED /reports/central-b-<report-job-id>.zip
```

The completion order can vary. The two `DOWNLOADED` lines confirm each ZIP was saved to persistent storage and checked for a CSV.

## 7. Download the CSVs to your workstation

Use the UUID from each `DOWNLOADED` filename as its `REPORT_ID`. Copy only the UUID. Run the commands with `oc` connected to **Cluster 1** so the download uses the same service account that requested the report.

```bash
CENTRAL_A='https://<central-a-hostname>'
CENTRAL_B='https://<central-b-hostname>'
REPORT_ID_A='<uuid-from-central-a-log-line>'
REPORT_ID_B='<uuid-from-central-b-log-line>'
OUT="$HOME/Downloads/rhacs-reports"
mkdir -p "$OUT"

download_report() {
  local central="$1" report_id="$2" name="$3" token
  token=$(oc -n rhacs-reporting create token report-collector \
    --audience=central.stackrox.io --duration=10m) || return 1

  printf 'Authorization: Bearer %s\n' "$token" |
    curl -fsS -H @- \
      "$central/v2/compliance/scan/configurations/reports/download?id=$report_id" \
      -o "$OUT/$name.zip" &&
    unzip "$OUT/$name.zip" -d "$OUT/$name"
}

download_report "$CENTRAL_A" "$REPORT_ID_A" central-a
download_report "$CENTRAL_B" "$REPORT_ID_B" central-b
```

Open **Downloads → rhacs-reports → central-a** and **central-b**. Check that each CSV contains the expected cluster and compliance results. If your workstation uses a private CA for these routes, configure `curl` with the trusted CA bundle.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Central returns `401` | Check the issuer, audience, token expiration, and issuer discovery and signing-key reachability. |
| Central returns `403` for `Compliance` or `Cluster` | Check the permission set, access scope, and `sub` rule on that Central. |
| Central returns `403` for a specific report ID | Use the report ID generated by `report-collector` and download it with the same identity. |
| **Report ready for download** is greyed out in the console | Check the requester. In the lab, the browser user could see the Job created by `report-collector`, and the collector identity could download it through the API. |
| TLS certificate verification fails | Configure trust for the CA serving that Central’s route. The original lab used a temporary TLS bypass. The customer manifest uses certificate verification. |

## Demo outcome

One CronJob on Cluster 1 used an OpenShift service account to generate and download compliance reports from two RHACS Centrals. The output was **one ZIP per Central**. For Ally’s three-Central environment, validate access to the third Central and test the collector issuer configuration wherever the Centrals use distinct issuers. Combining the CSVs into one report is a separate step.
