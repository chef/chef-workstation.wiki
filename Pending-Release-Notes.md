## Improvements
* FIPS Support for the OpenSSL v3.

## Bug Fixes
* Fixed the issue with the chef-workstation tray icon.

## Security
### Libxml2
Updated the libxml2 to v2.12.5 to overcome the following CVE.
* [CVE-2024-25062](https://www.cvedetails.com/cve/CVE-2024-25062/)

## Components
### Chef Infra Client
Updated Chef Infra Client to v18.4.12. See the [Chef Infra Client release notes](https://docs.chef.io/release_notes_client/) for a full list of improvements and features.

### Fauxhai
Updated the fauxhai-chef gem to v9.3.16. See the [changelogs](https://github.com/chef/fauxhai/blob/main/CHANGELOG.md#v9316-2024-03-27) for more information.

### Kitchen-dokken
Kitchen-dokken has been updated to v2.20.4.

### Kitchen-google
Kithchen-google has been updated to v2.6.0, replacing the google-api-client with google-apis-compute-v1. 

### Kitchen-vagrant
Updated the kitchen-vagrant to v2.0.0. See the [changelogs](https://github.com/test-kitchen/kitchen-vagrant/blob/main/CHANGELOG.md#200-2024-02-14) for more information.

### Knife-ec2
Updated the knife-ec2 to the v2.1.6 which adds support for the gp3 and io2 volume types.