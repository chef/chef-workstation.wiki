## Major Version Change

Starting with this release Chef Workstation is switching to a date-based versioning scheme. The major number represents the year, the minor number represents the month, and the patch number represents the build number. For example `20.5.111` would refer to the May 2020 release at build number 111.

We decided to switch to a date-based version because Chef Workstation is a collection of tools meant to be used by humans and not machines. Dates are easier to communicate about and reference, whereas SemVer is easier to convey API changes and backward-incompatible changes.

The Chef Workstation team introduced feature flags as a way of introducing new functionality or breaking changes alongside bundled tools updates. Feature flags will be documented in the release notes and Chef Workstation App tool.

This change gives us the ability to change human-centric tools more rapidly than strict adherence to SemVer allowed us to. We will not break major tool flows (except in the scope of a feature flag) but rather we want users to always stay up to date on the latest release and consume iterative updates to their tooling.

## Breaking Changes

### Foodcritic removal

Foodcritic has been removed from Chef Workstation. Users should instead use `cookstyle` for their cookbook static code analysis.

## Security Updates

### Git

The embedded git client has been updated to 2.26.2 to resolve [CVE-2019-1348](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-11008).

## Updated Components

### Ruby 2.7

* Bundler 2
* Rake 13

### Chef Infra Client 16

Chef Infra Client has been updated to Chef 15 with **8** new resources, target mode prototype functionality, `ed25519` SSH key support, and more. See the [Chef Infra Client 15 Release Notes ](https://github.com/chef/chef/blob/master/RELEASE_NOTES.md#chef-infra-client-150293) for more details.

### Inspec 4.18.108

Chef InSpec has been updated to 4.3.2 which includes the new InSpec AWS resource pack with **59** new AWS resources, multi-region support, and named credentials support. This release also includes support for auditing systems that use `ed25519` SSH keys.

### YAML recipes

`chef run` has been updated to add support for YAML based recipes.

### Gems

* bcrypt-pbkdf 1.1.0.rc1 - Fixes support for ed25519 keys in Train, which supports InSpec and the `chef` command line.

### Push Jobs Client

TODO

## Platform Support

Chef Workstation packages are now validated on Windows 10.

