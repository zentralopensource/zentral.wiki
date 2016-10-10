![](https://github.com/zentralopensource/zentral/wiki/images/Zentral_base_RGB.png)

# Zentral

## What is Zentral?

[Zentral](https://github.com/zentralopensource/zentral) is a new open-source project initiated by Apfelwerk in Summer/Fall 2015. [Zentral](https://github.com/zentralopensource/zentral) combines [osquery](https://osquery.io/)'s powerful endpoint inventory features with a flexible notification and action framework. Zentral also support [Google Santa](https://github.com/google/santa/blob/master/README.md) in a similar way. This enables one to identify and react to changes on OS X and Linux clients. Zentral consolidates the osquery information with inventory data from client management suites, e.g. JAMF Casper Suite, Munki and Sal. All details and events stored in a full text search engine. Zentral is can connect several inventory sources in parallel.


- Distribute osquery configurations 
- Distribute osquery ad-hoc via distributed queries
- Distribute Santa configurations 
- Trigger notifications for osquery results
- Trigger notifications for Google Santa policies
- Trigger notifications for inventory changes
- Trigger actions using custom commands received from ticketing system API (Zendesk API)
- Store all events in ElasticSearch 
- Integrate with Kibana4 + Prometheus 
- Integrate with JAMF Inventory / JSS-API
- Integrate with JAMF JSS-Webhooks
- Munki inventory (postflight)
- Munki inventory support from [Sal](https://github.com/salopensource/sal) incl. Groups, Business Units 

The project is under development, new features as well as improved documentation, more tutorials will be released over time.

## Features

Zentral is a new kind of tool. It will initially help #macadmins as an answer for the question:

> How can I run a TLS server for osquery?

We provide a central TLS server for osquery configurations and we add on the concept of probes with zentral/osquery - multiple osquery configurations can be combined with multiple actions and notifications. The same apply for Google Santa, we can centraly distribute binary black/whitelist policies based on signing certificates and sha265 hashes for macOS / OS X. We already integrate with JAMF JSS, Watchman Monitoring, Munki, and Sal API for inventory, we support Slack, SMS, email, ticketing systems like Zendesk, and push notifications - last but not least we install two open source time based visualisation tools along with Zentral: Kibana4 and Prometheus. The data received by Zentral can be searched, processed and visualised in these tools.

Zentral's main features are:

- Gateway to connect a full stack of open source software
- Provide multiple configurations for [osquery](https://osquery.io/) via a pull model over HTTPS
- Combine [osquery](https://osquery.io/) or [Santa](https://github.com/google/santa/blob/master/README.md) results with flexible notifications and configurable actions
- Metrics stored into in a full text search engine for time based processing
- Connects with existent inventory, for OS X clients managed with Munki, Sal Munki dashboard, or JAMF CasperSuite

Supported Actions/Notifications:
- Slack (notify into specific channels)
- Zendesk (ticket creation, with tags, additionally we can track back Zendesk ticket events into ElasticSearch)
- FreshDesk (ticket creation, with tags)
- GitHub (create issues/tickets, with tags)
- Email (send email to groups/individuals)
- Push notifications (via PushoverAPI to iOS, Android, etc.)
- JSS API (change group membership)
- JSS WebHooks (available in JSS 9.9x)
- other Webhooks supported

## Components
Zentral follows a modular approach and consists of multiple components. At it's core it is the intelligence to provide filtering and is a processing framework to interface with other tools.
A best breed of open source tools is deployed along with Zentral.Core into a operational state when you deploy and run Zentral.

- [Redis](<http://redis.io>) in-memory cache, used for event queues.
- [PostgreSQL](<http://www.postgresql.org/docs/>) persistent database for inventory and metadata.
- [ElasticSearch](<https://www.elastic.co/products/elasticsearch>), full-text search database for all event data
- [Kibana4](<https://www.elastic.co/products/kibana>), real-time analytics and visualization platform for events
- [Prometheus](<http://prometheus.io>), monitoring system with a time series database
- [Nginx](<http://nginx.org>), high performance web server

*Note*:
First deploy option is Docker based `docker-compose` we currently use in production, for quick test and evaluation deployment we also provide a AWS based AMI 'Zentral all in one' with build in Let's Encrypt support to create required TLS/SSL certs - please see the short 5min [video tutorial](https://www.youtube.com/watch?v=6J-VsnsqcQ8) to get started.


## Architecture
Zentral is a new kind of tool. It is build in python and runs on Django Web 1.10 framework.

These diagram illustrates the some architecture areas of Zentral and some of it's ecosystem components:

![](https://github.com/zentralopensource/zentral/wiki/images/overview1.png)
![](https://github.com/zentralopensource/zentral/wiki/images/overview2.png)

Zentral is build with a modular approach - we and hopefully the community will build other modules over time. The modular approach enables to expand, scale, load balance or even replace functional elements with similar tools where needed.


## Code Structure
Zentral is build in pure Python and is running in the Django Web Framework.
Latest code restructure enables us to run `osquery`,`santa` and `inventory` as Django Apps.
Our goal is to enable Zentral.core and other Zentral components to run along with other Django Apps for future benefit.
Currently we omitted to protect the Zentral Web interface with other than `.htaccess` - we think Django provides good solutions for access management and LDAP but rather love to work towards a unified approach with other Django based Projects like `Manana` by Oxford-IT, `Sal` by Graham Gilbert, `MunkiWebAdmin2` by Greg Neagle.


## Documentation

We have released Zentral for Docker based on `docker-compose`, please follow the [Zentral on Docker Tutorial](<https://github.com/zentralopensource/docs/blob/master/zentral-tutorial-ref.md>) to get started.

Additional documentation i.e. Zentral configuration, client enrollment, Santa setup, is currently a *work in progress*:

- [Zentral client setup](https://github.com/zentralopensource/docs/blob/master/zentral-client-enroll.md)
- [Zentral create probes for osquery/santa](https://github.com/zentralopensource/docs/blob/master/zentral-create-probes.md)
- [Zentral docker-commands](https://github.com/zentralopensource/docs/blob/master/zentral-docker-cmd.md)
- [Zentral AWS setup commands](https://github.com/zentralopensource/docs/blob/master/zentral-aws-cmd.md)
- [Zentral Web interface](https://github.com/zentralopensource/docs/blob/master/zentral-web-interface.md)
- [Zentral Google Santa notes](https://github.com/zentralopensource/docs/blob/master/zentral-santa-tutorial.md)


## Deployment

We provide full source code which include our `docker-composed` based option to deploy Zentral. New addition is a Ansible build, Packager created Amazon AWS 'Zentral all in one' AMI image (notes: t2.medium recommended, no ELB setup) - we provide this solution after receiving requests for quick evaluation, to provide a simple to get started test base for osquery, Google Santa for *macadmins*.


## Status

Zentral is currently under development, and code is ready for contribution.
Inventory can be taken from a JAMF CasperSuite JSS via API, clients using Munki for based macOS management will ship inventory directly from munki (we provide a enrollment package for Munki), alternatively we support Sal as an inventory source for clients using Munki. We support Watchman Monitoring as inventory source as well.
Current notifications are Slack, email, ticketing systems (Zendesk, FreshDesk, GitHub), push notifications and JSS API calls. We are considering further notifications and sources for inventory.
Visualization is Kibana4 and Prometheus, the provided Zentral deployment as well as AWS based AMI will run both tools along with Zentral.

Zentral is currently used stable in production in a medium sized environment with about 1000 mac clients.

*Note:*
We will next present Zentral at the [macad.uk conference](http://www.macad.uk/speakers/) in Feb 2017 in London.

## When does Zentral fit?

If you're a small to medium sized IT team, responsible for a fleet of mac clients and/or linux clients/servers. If you'd eager to combine the power of osquery, existing inventory, make use of time based event metrics over your fleet of clients, extend your team and tools with a new breed of flexible alerting and monitoring options.

Zentral is ideal as a starting point to integrate `osquery` with solutions you have already in place, start to extend and build up with the modular structure of Zentral.

Zentral is the one of the very few TLS based server for Google Santa


## When does Zentral may not fit?

If you're a large enterprise, have a dedicated budget and resources for big data analytics (Hive, Splunk), and use full Chef or Puppet managed clients you may have other solutions in place already.


## Example use cases:

**Example 1:** When a rogue USB device is detected, access to VPN or other corporate devices is revoked.

**Example 2:** When FileVault is disabled by the user, a specified folder containing sensitive files is deleted and the admin notified

**Example 3:** Third-party installed software that doesn't get used after 30 days can be automatically slated for removal in munki.


## Example Demo Video:

Enforce JAMF MDM trigger with Zentral and osquery:

<https://youtu.be/hdDoWK0A9TQ>

## Full Video tutorials:

19 Episodes of tutorials to get started:

Documentation for the tutorial videos:
<https://github.com/zentralopensource/docs/blob/master/zentral-tutorial-ref.md>