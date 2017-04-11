# Release notes - v0.4.0 - April 10, 2017

## What's new

* Better elasticsearch usage

  * fix index auto creation and configuration
  * Xms and Xmx in docker-compose.yml to cap the heap
  * default to 1 shard
  * log index creation

* Fix deletion of misconfigured jamf instance

  It is now possible to delete a jamf instance that is unreachable

* Fix jamf group membership change event processing 

* Use a better method to get the serial number of the machine in the postinstall script of the enrollment packages. Fix the issues with the MacPro5,1.

* Add REMOVE and SILENT_BLACKLIST policies to Santa rules.

* Add macOS enrollment package signature

* Build product archives for easier enrollment

  * Option to include a Santa or Osquery release in the enrollment packages
  * SimpleMDM contrib app to manage enrollment packages

## Change affecting current deployments

To build a product archive including Santa, we need to extract the Santa package from the dmg release. We use `7z` for that. On an Debian or Ubuntu system, you need to install the `p7zip-full` package.