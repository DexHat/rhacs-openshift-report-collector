# RHACS Compliance Report Collector on OpenShift

This demo uses an OpenShift CronJob on Cluster 1 to generate and download compliance reports from two Red Hat Advanced Cluster Security for Kubernetes (RHACS) Central instances. The Job uses a short-lived OpenShift service account token to authenticate to both Centrals.

![rhacs-openshift-report-collector](./docs/Image%201.png)

## Start here

| Order | File | What you will do |
| --- | --- | --- |
| 1 | [Prepare the lab](rhacs-openshift-reporting-lab-setup.md) | Set up two OpenShift clusters and two RHACS Centrals, then verify a compliance schedule on each Central. |
| 2 | [Configure reporting access](rhacs-openshift-reporting-access-setup.md) | Create the collector project and service account on Cluster 1. Configure the reporting role and Machine Access mapping on each Central. |
| 3 | [Run the reporting CronJob](rhacs-openshift-reporting-cronjob.md) | Configure the manifest, trigger a one-time Job, and download and open the CSVs. |
| Used in step 3 | [CronJob and storage manifest](rhacs-report-both-centrals.yaml) | Fill in both Central URLs and scan schedule IDs. Apply the YAML from Cluster 1 when the CronJob guide calls for it. |

## Verify the result

The Job logs show `DOWNLOADED` for both Centrals. Each downloaded ZIP contains a compliance CSV for the expected cluster.

The original ROSA HCP lab used a shared OIDC issuer. Repeat the test with distinct issuers to verify that Central B can accept the collector's Cluster 1 identity in that topology.
