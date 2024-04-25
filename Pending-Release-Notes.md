## Improvements

- Added support for FIPS in OpenSSL v3.

## Bug Fixes

- Fixed an issue with the Chef Workstation tray icon.

## Security

### Libxml2

Updated the libxml2 to v2.12.5 to address the following CVE:

- [CVE-2024-25062](https://www.cvedetails.com/cve/CVE-2024-25062/)

## Components

### Chef Infra Client

Updated Chef Infra Client to v18.4.12. See the [Chef Infra Client release notes](https://docs.chef.io/release_notes_client/) for a full list of improvements and features.

### Fauxhai

Updated fauxhai-chef to v9.3.16. See the [fauxhai changelogs](https://github.com/chef/fauxhai/blob/main/CHANGELOG.md#v9316-2024-03-27) for more information.

### kitchen-dokken

Updated kitchen-dokken to v2.20.4.

### kitchen-google

Updated kitchen-google to v2.6.0, which replaces the google-api-client Ruby gem with google-apis-compute-v1. 

### kitchen-vagrant

Updated kitchen-vagrant to v2.0.0. See the [changelogs](https://github.com/test-kitchen/kitchen-vagrant/blob/main/CHANGELOG.md#200-2024-02-14) for more information.

### knife-ec2

Updated knife-ec2 to v2.1.6, which adds support for the gp3 and io2 volume types.