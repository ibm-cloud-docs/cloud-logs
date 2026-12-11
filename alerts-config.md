---

copyright:
  years:  2024, 2026
lastupdated: "2026-12-10"

keywords:

subcollection: cloud-logs

---

{{site.data.keyword.attribute-definition-list}}



# Configuring alerts in {{site.data.keyword.logs_full_notm}}
{: #alerts-config}

Create an alert in {{site.data.keyword.logs_full_notm}} for early detection of anomalies, proactive incident response, or improved mean time to resolution (MTTR).


## Prereqs
{: #alerts-config-prereqs1}
{: ui}

- Learn about alerts in {{site.data.keyword.logs_full_notm}}. For more information, see [Alerting](/docs/cloud-logs?topic=cloud-logs-alerts).
- Check that you have an [{{site.data.keyword.en_short}} instance](/catalog/services/event-notifications){: external} that is in the same account as your {{site.data.keyword.logs_full_notm}} instance and permisions to configure resources in the {{site.data.keyword.en_short}} instance.
- Check that the outbound integration between the {{site.data.keyword.logs_full_notm}} instance and the {{site.data.keyword.en_short}} instance is configured. For more information, see [Configuring an outbound integration to connect](/docs/cloud-logs?topic=cloud-logs-event-notifications-configure).


## Launch alerts management
{: step}
{: #alerts-config-1}
{: ui}

Complete the following steps:

1. In the console, click the **Navigation Menu** icon ![Navigation Menu icon](../icons/icon_hamburger.svg) **> Resource list**> **Observability**.
2. Select your instance of {{site.data.keyword.logs_full_notm}}.
3. In the {{site.data.keyword.logs_full_notm}} navigation, click the **Alerts** icon ![Alerts icon](../icons/alerts_icon.svg "Alerts") > **Alerts Management**.
4. Click **New alert**.


## Choose the type of alert to configure
{: step}
{: #alerts-config-2}
{: ui}

Complete the following steps:

1. Choose the alert type. For more information, see [Alert types](/docs/cloud-logs?topic=cloud-logs-alerts#alert-types).

2. In the *Details* section, complete the following steps:

    1. Enter a name.

        - The maximum length of the name is 4096 characters.

    2. [Optional] Enter a description.

        - The maximum length of the description is 4096 characters.



    3. [Optional] Add one or more labels.

        Labels are key:value pairs that you can use later for quick searching.


## Specify the logs that will be analyzed against the filtering criteria
{: step}
{: #alerts-config-3}
{: ui}

Complete the following steps to specify the logs that will be analyzed against the filtering criteria: 

1. Specify the logs that will be returned as part of the alert by using the query builder or a `Lucene` search query. With the query builder, you can define the filter without writing a lucene query. Select a field attribute, and combine multiple conditions by using the `AND` or `OR` operators. 

With a Lucene query: 

    You can define a query that filters based on a free text string. For example, to trigger an alert when POST requests that have a return code of 403 are identified, you can enter `"POST 403"` as your search query. The query will look for logs that include the value `403` and `POST`.

    You can define a query that filters logs where a specific field matches the value in the query. For example, you can define a query to search for the value production in the environment field: `environment:"production"`

    You can define a query that filters logs where a specific field matches a range of numeric values using the format `[START_VALUE TO END_VALUE]`. For example, to search for logs that have 2xx status codes for a field `RC`, you can use the query: `rc.numeric:[400 TO 499]`

    You can define a query that filters logs where a specific field matches a regular expression (RegEx). Wrap the RegEx expression with `/`. For example, you can define a query to search for different regions such as `west-europe-1, west-europe-2, west-us-1` in a field region: `region:/west-(europe|us)-[12]/`

    You can define complex queries that use the Boolean operators `AND`, `OR`, and `NOT`. For example, you can define a query such as `environment:"production" AND status.numeric:[400 TO 499] NOT region:/west-(europe|us)-[12]/`

2. Add additional filtering of logs by choosing 1 or more applications.

3. Add additional filtering of logs by choosing 1 or more subsystems.

4. Add additional filtering of logs by choosing 1 or more log severites.

    Valid values are: `Debug`, `Verbose`, `Info`, `Warning`, `Error`, and `Critical`.


## Specify the triggering condition
{: step}
{: #alerts-config-4}


Specify the triggering condition that is evaluated against the data included for analysis for this alert.

You must define your triggering condition. Do not leave the triggering condition configuration blank or you will have all logs generating alerts.
{: important}

This condition you specifies differs depending on the alert type. 

| Alert type | Condition configuration information |
|------------|-------------------------------------|
| Standard alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-standard#alerts-config-4-std) |
| Time relative alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-time-relative#alerts-config-4-tr) |
| Unique count alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-unique-count#alerts-config-4-uc) |
| Ratio alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-ratio#alerts-config-4b-ratio) |
| New value alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-new-value#alerts-config-4-nv) |
| Metric alerts | [Configuration information](https://cloud.ibm.com/docs/cloud-logs?topic=cloud-logs-alerts-config-metric#alerts-config-4b-metric) |
| Flow alerts | [Configuration information](/docs/cloud-logs?topic=cloud-logs-alerts-config-flow#alerts-config-4-flow) |
{: caption="Condition configuration details by alert type" caption-side="bottom"}

## Configure the notification details
{: step}
{: #alerts-config-5}
{: ui}

Complete the following steps:

1. Configure **Notify every** to define how often you want to get an event once the alert is triggered. By default is set to 0 hours and 10 minutes.

2. Enable **Resolve automatically** to get an event when the event has been resolved.

    When the alert's condition is no longer triggering events, the event that is triggered initially is marked as resolved.

3. Enable **Enable phantom mode** to indicate that this alert is a phantom alert.

    A Phantom alert serves as a building block for flow alerts.

    A Phantom alert does not trigger independent event notifications.

    When you enable this option, *Notifications* section  is removed from the alert definition.

4. Add an integration.

    You must have an outbound integration defined to be able to add an integration. For more information, see [Configuring the integration with the Event Notifications service](/docs/cloud-logs?topic=cloud-logs-event-notifications-configure). 


## Set a schedule and what log content to include
{: step}
{: #alerts-config-6}
{: ui}

Complete the following steps:

1. In the *Schedule* section, set a Schedule to control when this alert is enabled. You can choose specific days and times.

2. In the *Notification Content* section, define whether you want to include a sample log line or only some fields in the event that is triggered.

    Choose specific JSON keys to include in the alert notification, or leave this blank to include the full log text in the alert message:

    - Option 1: Leave blank to include one log line that matches the filtering conditions of the alert.

    - Option 2: Specify JSON keys to include selected fields in the format of key:value pairs. Notice that to be able to add fields, your log records must be in JSON format.

       JSON keys containing a `.` in their name cannot be used as selected fields.
       {: restriction}

    - Option 3: Specify a  JSON path as the filter.

When an alert is triggered, there are limitations to the amount of data that is included in the event. For more information on these limitations, see [Data size](/docs/cloud-logs?topic=cloud-logs-event-payload#event-payload-2).
{: note}

## Save the alert configuration
{: #alerts-config-7}
{: step}
{: ui}



2. Click **CREATE ALERT**.

## Verifying your alert
{: #alerts-config-next}
{: step}

Trigger an alert. Once an alert is triggered and processed, the system sends notifications to the designated users or teams through various channels such as email, Slack, SMS, or integrated incident management platforms. You can then go to the *Incidents* page to see information about the alerts that are triggered. For more information, see [Managing triggered alerts in {{site.data.keyword.logs_full_notm}}](/docs/cloud-logs?topic=cloud-logs-incidents).



## Viewing the details of an alert
{: #alerts-config-view}
{: ui}

Complete the following steps:

1. Open the *Alerts Management* page. For more information, see [Launch alerts management](/docs/cloud-logs?topic=cloud-logs-alerts-config&interface=ui#alerts-config-view).

2. In the *Alert Definitions* list, find the alert. To narrow the list, select one or more alert types in the *Type* filter, or enter a name in the **Search by alert name** field.

    The list shows the name, type, last triggered time, [priority](/docs/cloud-logs?topic=cloud-logs-priorities), labels, last modified time, and whether the alert is enabled.

3. Click the alert name to open the details pane.

    The details pane shows the following information:

    * **Alert State**: The state of the alert over time (*Alerting*, *OK*, *No Data*, or *Suppressed*). By default, the chart shows the last hour.
    * **Query**: The query that the alert evaluates, and any **Group by** fields.
    * **Conditions**: The priority and the condition that triggers the alert.
    * **Active suppressions**: Whether a suppression rule is in effect for the alert.


## Editing an alert
{: #alerts-config-edit}
{: ui}

To edit an alert, complete the following steps:

1. Open the details pane of the alert. For more information, see [Viewing the details of an alert](#alerts-config-view).

2. Click the **Edit** icon.

3. Change the alert configurations. For more information, see the sections earlier in this topic, beginning with [Choose the type of alert to configure](/docs/cloud-logs?topic=cloud-logs-alerts-config&interface=ui#alerts-config-2).

4. Click **Save changes**.
