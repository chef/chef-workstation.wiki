## Bug Fixes

We resolved two regressions in the 21.2.278 release of Chef Workstation:

* A failure in `mixlib-archive` when running `berks install`
* Failures using the `azurerm` provider in Test Kitchen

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
