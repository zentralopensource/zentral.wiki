# Zentral event types 

This is an overview of event types available for filtering a "event probe" in Zentral. These attributes can be used for filtering and search events from the event store (by default this is ElasticSearch).


### Events

##### event tags

- audit
- heartbeat
- inventory_update
- jamf
- jamf_beat
- jamf_webhook
- monolith
- munki
- nagios
- osquery
- santa
- zendesk
- zentral

##### event types

    - audit
    - inventory_business_unit_update
    - inventory_deb_package_update
    - inventory_group_update
    - inventory_heartbeat
    - inventory_link_update
    - inventory_machine_added
    - inventory_machine_update
    - inventory_network_interface_update
    - inventory_os_version_update
    - inventory_osx_app_instance_update
    - inventory_puppet_node_update
    - inventory_reference_update
    - inventory_system_info_update
    - inventory_teamviewer_update
    - jamf_change_management
    - jamf_computer_added
    - jamf_computer_checkin
    - jamf_computer_inventory_completed
    - jamf_computer_policy_finished
    - jamf_computer_push_capability_changed
    - jamf_mobile_device_checkin
    - jamf_mobile_device_command_completed
    - jamf_mobile_device_enrolled
    - jamf_mobile_device_push_sent
    - jamf_mobile_device_unenrolled
    - jamf_patch_software_title_updated
    - jamf_push_sent
    - jamf_rest_api_operation
    - jamf_scep_challenge
    - jamf_shutdown
    - jamf_smart_group_computer_membership_change
    - jamf_smart_group_mobile_device_membership_change
    - jamf_software_server
    - jamf_startup
    - monolith_munki_request
    - monolith_repository_update
    - monolith_sync_catalogs_request
    - monolith_update_cache_server_request
    - munki_event
    - munki_request
    - nagios_host_event
    - nagios_service_event
    - osquery_distributed_query_result
    - osquery_enrollment
    - osquery_file_carve
    - osquery_request
    - osquery_result
    - osquery_status
    - santa_event
    - santa_preflight
    - zendesk_comment_creation
    - zendesk_ticket_creation
    - zentral_command
    - zentral_failed_login
    - zentral_login
    - zentral_logout
    - zentral_machine_conflict

---

### Inventory filter

###### Business units

- business units
    
    scope filter to one or more business units

###### Tags

- tags

    scope filter for one or more business tags


###### Platforms

- Linux
- macOS
- Windows
- Android
- iOS

    scope filter per platform 


###### Types

- Desktop
- Laptop
- Mobile
- Server
- Tablet
- Virtual machine

    scope filter per machine type

### Metadata filter 

###### Audit

    auditd / openBSM events, collect events from filebeat 

- audit

###### Heartbeat

    heartbeats from inventory


###### Inventory update

    Common events from inventory sources

- inventory_business_unit_update
- inventory_deb_package_update
- inventory_group_update
- inventory_heartbeat
- inventory_link_update
- inventory_machine_added
- inventory_machine_update
- inventory_network_interface_update
- inventory_os_version_update
- inventory_osx_app_instance_update
- inventory_puppet_node_update
- inventory_reference_update
- inventory_system_info_update
- inventory_teamviewer_update

###### Jamf

    All Events from JamfPro 

###### Jamf beat

    JAMFSoftwareServer.log, JAMFChangeManagement.log aggreated with filebeat from jamfPro

###### Jamf webhook

    Incoming webhook events from JamfPro (JSS)

- jamf_change_management
- jamf_computer_added
- jamf_computer_checkin
- jamf_computer_inventory_completed
- jamf_computer_policy_finished
- jamf_computer_push_capability_changed
- jamf_mobile_device_checkin
- jamf_mobile_device_command_completed
- jamf_mobile_device_enrolled
- jamf_mobile_device_push_sent
- jamf_mobile_device_unenrolled
- jamf_patch_software_title_updated
- jamf_push_sent
- jamf_rest_api_operation
- jamf_scep_challenge
- jamf_shutdown
- jamf_smart_group_computer_membership_change
- jamf_smart_group_mobile_device_membership_change
- jamf_software_server
- jamf_startup

###### Monolith

    Munki monolith repository updates, catalog an manifest vents vents from JamfPro (JSS)

- monolith_munki_request
- monolith_repository_update
- monolith_sync_catalogs_request
- monolith_update_cache_server_request

###### Munki

    Munki events, shipping from postflight during automatic and manual managedsoftwareupdate run

- munki_event
- munki_request

###### Nagios

    Nagios or Icinga2 events from infrastructure
 
- nagios_host_event
- nagios_service_event

###### Osquery

    Events from client connecting with Osquery TLS server

- osquery_distributed_query_result
- osquery_enrollment
- osquery_file_carve
- osquery_request
- osquery_result
- osquery_status

###### Santa

    Events from client connecting with Santa TLS server

- santa_event
- santa_preflight

###### Zendesk

    Events from Zendesk API trigger
- zendesk_comment_creation
- zendesk_ticket_creation

###### Zentral

    Zentral internal events, command via Ticketing systems, login/logout events, machine conflict events

- zentral_command
- zentral_failed_login
- zentral_login
- zentral_logout
- zentral_machine_conflict
