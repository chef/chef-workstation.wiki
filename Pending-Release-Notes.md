## Bug Fixes

We resolved two regressions in the 21.2.278 release of Chef Workstation:

* A failure in `mixlib-archive` when running `berks install`
* Failures using the `azurerm` provider in Test Kitchen

## Chef Infra Client

Chef Infra Client has been updated to 16.10.17. This release resolves two bugs:

- Fixed the `mount` resource for network mounts using the root level as the device. Thanks [@ramereth](https://github.com/ramereth)! 
- Resolved a Compliance Phase failure with profile names using the `@` symbol.

## Test Kitchen

kitchen-inspec 2.4
kitchen-openstack to 6.0

## Cookstyle

Cookstyle has been updated to provide links to our new Cookstyle cop documentation on docs.chef.io.

## Security

OpenSSL has been upgraded to 1.0.2y to resolve the following CVEs:

* [CVE-2021-23841](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-23841)
* [CVE-2021-23839](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-23839)
* [CVE-2021-23840](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-23840)

## Platform Updates

We are no longer producing packages of Chef Workstation for macOS 10.13.
