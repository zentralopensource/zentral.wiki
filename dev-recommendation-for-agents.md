# Recommendations for agents

How to push events to a Zentral contrib app.

## Definitions

 * **Agent**: the software generating events
 * **Client**: the computer on which the **agent** is running

## Transport

`HTTP` `POST` over `TLS`

Zentral can be deployed on-premises with a self signed certificate or a certificate signed by a certificate authority that is not included in the OS. It **must** be possible to specify a certificate chain to be used by your agent to communicate with Zentral.

The agent can compress the payload. In that case, it must specify a `Content-Encoding` header.

Example: `Content-Encoding: gzip`


## Authentication

In order of preference:

 * `Authorization` `HTTP` header with the Zentral enrollment secret.
   
   Example: `Authorization: ZENTRAL-API-SECRET THE_ENROLLMENT_SECRET`
 
 * Custom `HTTP` header with the Zentral enrollment secret.
 
   Example: `X-Zentral-API-Secret: THE_ENROLLMENT_SECRET`
 
 * Zentral enrollment secret in the `URL`.
 	
 	Example: `/your_product/THE_ENROLLMENT_SECRET/post_event/`
 
 * Basic Auth with the Zentral enrollment secret used as a password.


## Payload

A `JSON` object containing:

* One or more events, each one with a UTC timestamp or ISO 8601 date

* Basic client information so that Zentral can identify it:

 * serial number (required)
 * hostname / computer name (required)
 * OS name (optional)
 * OS version (XX.XX.XX optional) / OS build (str, optional)
 * hardware model (example: `MacBook8,1`, optional)
 * ID of the client in your system (required if existing)

If possible, identify the version of your agent in the `User-Agent` header.

Example: `User-Agent: osquery/2.3.3`.


## Configuration

All of the above should be configurable. not only for Zentral, but eventually for other systems:

 * URL of the API endpoint

   Required

 * enrollment secret OR list of custom header name/value pairs
 
   Optional if enrollment secret in URL
   
   The custom headers can be usefull to communicate with other APIs.
   
 * path to a full certificate chain

   Optional if your agent has access to the OS certificates and the certificate used is signed by an accepted authority
   
 * Maximum number of events to send in a POST
   
   
## Offline behaviour

The agent should maintain a list of events that it hasn't been able to post to zentral and try to post them regularly.

The agent can discard the oldest events in order to limit the storage usage and the network traffic.

Ideally, the agent would post status updates to a seperate API endpoint to indicate if some events were discarded, when it started, …

Example: osquery

```json
{'filename': 'events.cpp',
 'line': '282',
 'message': 'Expiring events for subscriber: disk_events (limit 1000)',
 'severity': '1',
 'version': '2.3.3'}
```

