# Improvements

## Chef CLI

The `chef shell-init` CLI command has been improved to not updated the `SHELL` env variable with the Chef Workstation path if it is already in the PATH variable.

We have also removed two of the legacy Chef Workflow (Delivery) commands in the chef-cli since Chef Workflow is EOL as of December 2020.
- `chef generate cookbook --workflow` will now warn that the `--workflow` flag is no longer supported and generate a cookbook without a Chef Workflow build-cookbook instead.
- `chef generate build-cookbook` will warn that build-cookbook generation is no longer supported and exit with an error.

## Chef Infra Client

Chef Infra Client has been updated from 16.12.3 to 16.13.16

## Cookstyle

Cookstyle has been updated from 7.10.0 to 7.10.1, which improves offense detection and autocorrelation in Ruby code.

## Fauxhai

The Fauxhai engine used to mock Ohai data in ChefSpec tests has been updated to 9.0. This release removes all previously deprecated Fauxhai definitions which have alerted during their use over the last year. These platforms have been removed either due to the platform reaching end-of-life status with the vendor or newer minor releases of the platform being available in Fauxhai.

In general, make sure to write ChefSpec tests that reference the major version (or no version at all) of the platform so that Fauxhai can automatically pick the latest version. Allowing Fauxhai to best chose the version of the minor or major platform release ensures your specs continue to run as new platforms are released and older Fauxhai data is removed.

To automatically migrate ChefSpec tests to use newer platforms you use the [Chef/Deprecations/DeprecatedChefSpecPlatform](https://docs.chef.io/workstation/cookstyle/chef_deprecations_deprecatedchefspecplatform/) Cookstyle cop, which will autocorrect many specs:

`cookstyle -a --only Chef/Deprecations/DeprecatedChefSpecPlatform`

### Platforms Removed

- AIX 6.1
- Amazon Linux 2015.03
- Amazon Linux 2015.09
- Amazon Linux 2016.03
- Amazon Linux 2016.09
- Amazon Linux 2017.03
- Amazon Linux 2017.09
- CentOS 5.11
- CentOS 6.9
- CentOS 7.5.1804
- CentOS 7.6.1810
- Debian 8.11
- Debian 9.8
- Debian 9.9
- Fedora 29
- Fedora 30
- FreeBSD  11.1
- Linux Mint 18.3
- macOS 10.13
- OpenSUSE 15.0
- OpenSUSE 15.1
- Oracle Linux 5.11
- Oracle Linux 6.9
- Red Hat Linux 5.11
- Red Hat Linux 6.9
- Red Hat Linux 7.4
- Red Hat Linux 7.5
- Red Hat Linux 7.6
- Suse Enterprise Linux 12.3
- Ubuntu 14.04
- Windows 20008 R2

## Chef InSpec

Chef InSpec has been updated from 4.29.3 to 4.36.4 with the following improvements and bug fixes:

### New Features

- Added the selinux resource which includes support for modules and booleans.
- Added the pattern input option for DSL and metadata inputs.
- Added the `members_array` property for group & groups resources.
- Train now reads the username and port from the `.ssh/config` file and will use these values if present.
- Added the new `--reporter-include-source` CLI option, which includes the source code of the controls in the output of the CLI reporter. 
- Added ability to pass inputs to InSpec shell using input file and cli.
- Commands can now be set to timeout using the [command resource](https://docs.chef.io/inspec/resources/command/) or the [`--command-timeout`](https://docs.chef.io/inspec/cli/) option in the CLI. Commands timeout by default after one hour.
- Added the [`--docker-url`](https://docs.chef.io/inspec/cli/) CLI option, which can be used to specify the URI to connect to the Docker Engine.
- Added support for targeting Linux and Windows containers running on Docker for Windows.

### Bug Fixes

- Fix SSH Timeout PTY allocation. We fixed a bug that caused occasional failures in some command resources that use SSH transport and were mistakenly allocated a pseudoterminal (PTY) when setting a timeout. In some cases, the PTY changed how the resource was interpreted. This fix only uses PTY when explicitly requested.
- Fixed the group resource when a member does not exist.
- Hash inputs will now be loaded consistently and accessed as strings or symbols. 

## Test Kitchen

### Digital Ocean

The `kitchen-digitalocean` driver has been updated to remove support for legacy platform values that no longer exist on Digital Ocean: `CoreOS`, `Ubuntu17`, `CentOS6` and to add support for `RancherOS`. A new getting started guide has also been added to the Test Kitchen docs at https://kitchen.ci/docs/drivers/digitalocean/.

### Amazon AWS

The `kitchen-ec2` driver for Amazon AWS has been updated to support GP3 EBS volume types on instances and to properly cleanup EBS volumes on termination on RHEL-based platforms. Thanks for the GP3 fix [@bdwyertech](https://github.com/bdwyertech)!

# Platform Support

Ubuntu 16.04 packages will no longer be produced for Chef Workstation as Ubuntu 16.04 became EOL at the end of April 2021.

# Security

## Ruby 2.7.3

Ruby has been updated to 2.7.3, which provides a large number of bug fixes and also resolves the following CVEs:

- [CVE-2021-28966](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-28966)
- [CVE-2021-28966](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-28966)

## git 2.31.1

The embedded git client in Chef Workstation has been updated to 2.31.1 to resolve [CVE-2021-21300](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-21300)
