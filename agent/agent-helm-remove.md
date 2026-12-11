---

copyright:
  years:  2024, 2026
lastupdated: "2026-12-10"

keywords:

subcollection: cloud-logs

---

{{site.data.keyword.attribute-definition-list}}


# Uninstalling the {{site.data.keyword.agent}} using a Helm chart
{: #agent-helm-remove}

You can use Helm chart to uninstall the {{site.data.keyword.agent}} from a cluster.
{: shortdesc}


## Before you begin
{: #agent-helm-remove-prereqs}

- Make sure you have access to the cluster with permissions to remove the agent.

- Take a copy of the current config map for the logging agent. Run: `kubectl get cm logs-agent -n ibm-observe -o yaml > logging-agent-backup-cm.yaml`

- Install the following CLIs:

    - The {{site.data.keyword.cloud_notm}} CLI to log in to the {{site.data.keyword.cloud_notm}} and manage {{site.data.keyword.cloud_notm}} services such as creating an API key.

    - The Kubernetes CLI to manage Kubernetes clusters by using `kubectl` commands. [Learn more](/docs/containers?topic=containers-cli-install).

    - The Openshift CLI to manage OpenShift clusters from the command line. [Learn more](/docs/openshift?topic=openshift-cli-install).

    - The latest release of the version 3 [Helm CLI](https://github.com/helm/helm/releases)

- Read about [the {{site.data.keyword.agent}}](/docs/cloud-logs?topic=cloud-logs-agent-about).


## Uninstall the {{site.data.keyword.agent}}
{: #agent-helm-remove-0}

Complete the following steps to remove a {{site.data.keyword.agent}}:

1. Log in to the cluster.

    To log in to a Kubernetes cluster, see [Access your cluster](/docs/containers?topic=containers-access_cluster).

    To log in to an Openshift cluster: {{site.data.keyword.openshiftlong_notm}} is integrated with IBM Cloud Identity and Access Management (IAM). With IAM, you can authenticate users and services by using their IAM identities and authorize actions with access roles and policies. When you authenticate as a user through the Red Hat OpenShift console, your IAM identity is used to generate a Red Hat OpenShift login token that you can use to log in to the command line. You can automate logging in to your cluster by creating an IAM API key or service ID to use for the oc login command. For more information, see [Accessing clusters from automation tools](/docs/openshift?topic=openshift-cluster-access-automation){: external}. For example, complete the steps in [Using a service ID to log in to clusters](/docs/openshift?topic=openshift-cluster-access-automation#access-service-id){: external} to log in to your cluster.

2. Run the helm uninstall to remove the resources created by the Helm chart

   ```sh
   helm uninstall <install-name> -n ibm-observe
   ```
   {: codeblock}

    where:

    - `<install-name>` is the name of the helm installation (`logs-agent`). You can run the following command to get the install name: `helm list -n ibm-observe`
