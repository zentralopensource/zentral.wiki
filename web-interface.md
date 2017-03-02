# Zentral web interface details

Zentral web interface details:

- Django 1.10 Web Framework
- Bootstrap 3
- Nginx

This section is a short example overview from various areas in Zentral web interface as well as [Kibana4](<https://www.elastic.co/products/kibana>) and [Prometheus](<http://prometheus.io>)

## Zentral Inventory

#### Inventory overview

List of devices in Inventory

![](images/webui/inventory_overview.png)


#### Inventory detail view

Device detail view with basic facts and apps (synced from external inventory like Sal or JAMF Software Server)

![](images/webui/inventory_detail.png)

#### Inventory events

Event details on sync with external Inventory via API connection (Sal or JAMF Software Server)

![](images/webui/inventory_events.png)


### Inventory Events > osquery

Details on osquery features and functionality: [osquery](<https://osquery.io>)


#### osquery results

Results from osquery **Probes** returned to Zentral.

![](images/webui/osquery_results.png)

#### osquery status

Status events returned from osquery as scheduled on client devices.

![](images/webui/osquery_status.png)

### Inventory Events > Santa

Details on Google Santa features and functionality: [Google Santa](<https://github.com/google/santa>)

#### santa events

Events returned from Google Santa binary on client device.

![](images/webui/santa_events.png)

#### santa sync

Sync details returned from Google Santa binary on client device.

![](images/webui/santa_sync.png)


### Zentral Probes

#### Probes view

##### osquery probes
Zentral Probe detail view (no editing in Web UI currently) with direct link to Kibana4 UI [Elasticsearch button].

Notification actions for this osquery probe will send notification to:

- Slack notification
- Zendesk ticket creation
- JSS API - Group membership in JSS will changed as result (Demo video: [Enforce JAMF MDM trigger with Zentral and osquery](<https://youtu.be/hdDoWK0A9TQ>) )
- SMS sended via Twilio gateway


![](images/webui/probe_usb_zentral.png)

Zentral Probe for community pack with direct link to Kibana4 UI [Elasticsearch button].

![](images/webui/osquery_packs.png)

Zentral Probe for FIM with file paths to monitor.

![](images/webui/osquery_fim.png)

##### Santa probes
- Slack notification
- Push notification to iOS via [Pushover]

![](images/webui/probe_santa_zentral.png)

### Zentral distributed query

Results for a osquery distributed query (details: [osquery distributed](<https://osquery.readthedocs.org/en/latest/installation/cli-flags/#distributed-flags>) )

![](images/webui/distributed_query_results.png)

Create a new distributed query

![](images/webui/distributed_query_create.png)

#### Kibana / Elasticsearch

Probe results displayed in Kibana4 UI with details from the Elasticsearch database.

![](images/webui/probe_usb_kibana.png)


## Prometheus

#### Application time series view

Time series overview of Application version changes (Firefox as example) sourced from all client devices.

![](images/webui/prometheus_apps.png)

#### OS X versions time series view

Time series overview of OS X version updated sourced from all client devices.

![](images/webui/prometheus_osx_vers.png)

---
