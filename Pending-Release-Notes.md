## Major Version Change

Starting with this release, Chef Workstation is switching to a date-based versioning scheme. The major number represents the year, the minor number represents the month, and the patch number represents the build number. For example `20.5.111` would refer to the May 2020 release at build number 111.

We decided to switch to a date-based version because Chef Workstation is a collection of tools meant to be used by humans and not machines. Dates are easier to communicate about and reference, whereas SemVer is easier to convey API changes and backward-incompatible changes.

The Chef Workstation team introduced feature flags as a way of introducing new functionality or breaking changes alongside bundled tool updates. The Chef Workstation team will document feature flags in the release notes and Chef Workstation App tool.

This change gives us the ability to change human-centric tools more rapidly than strict adherence to SemVer allowed us to. We will not break major tool flows (except in the scope of a feature flag) but rather we want users to always stay up-to-date on the latest release and consume iterative updates to their tooling.

## Breaking Changes

### Foodcritic removal

Foodcritic has been removed from Chef Workstation. Users should instead use `cookstyle` for their cookbook static code analysis. See the [blog post](https://blog.chef.io/goodbye-foodcritic/) for more details.

## Security Updates

### Git

The embedded git client has been updated to 2.26.2 to resolve [CVE-2019-1348](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-11008).

## Updated Components

### Chef Infra Client 16

Chef Infra Client has been updated to Chef 16 which adds tons of features while reducing size on disk by 30%. 

Additionally, `chef run` has been updated to add support for YAML based recipes introduced in Chef Infra Client 16. Users can specify a YAML recipe in the same way that they would normally specify a ruby recipe (`chef run target chef_repo/recipes/my_recipe.yml`).

See the [Chef Infra Client 16 Release Notes ](https://docs.chef.io/release_notes/#whats-new-in-160) for more details.

### Inspec 4.18.108

Chef InSpec has been updated to 4.18.108 which adds support for gem sources other than Rubygems.org and adds extended support to the `virtualization` resources. See the Release Notes[1](https://discourse.chef.io/t/chef-inspec-4-18-104-released/16904)[2](https://discourse.chef.io/t/chef-inspec-4-18-108-released/16998) for more details.

### Ruby 2.7

Chef Workstation's ruby installation has been updated from Ruby 2.6 to Ruby 2.7, which includes many features available for use in resources and libraries.

See https://medium.com/rubyinside/whats-new-in-ruby-2-7-79c98b265502 for details on many of the new features.

### Gems

* bcrypt-pbkdf 1.1.0.rc1 - Fixes support for ed25519 keys in Train, which supports InSpec and the `chef` command line.
* Chefstyle 1.0.2
* Cookstyle 6 - a major version change for Cookstyle, with a significant update in the RuboCop engine including hundreds of bug fixes and new features. Over a dozen new cops have been added permitting detection and correction of issues in Chef Infra code! See release notes for [6.0.19](https://discourse.chef.io/t/cookstyle-6-0-19-released-with-9-new-chef-cops/16833), [6.1.6](https://discourse.chef.io/t/cookstyle-6-1-6-released-with-5-new-chef-cops/16861), [6.2.5](https://discourse.chef.io/t/cookstyle-6-2-5-released-with-2-new-chef-cops/16886), and [6.3.4](https://discourse.chef.io/t/cookstyle-6-3-4-released-with-2-new-chef-cops/16963)  
* Fauxhai 8
* kitchen-azurerm 0.17
* kitchen-ec2 3.4
* kitchen-openstack 5 (new addition)
* kitchen-vcenter 2.7
* knife-cloud 3
* knife-vcenter 4
* mixlib-install 3.12
* Ohai 15.9

### Push Jobs Client

TODO

## Platform Support

Chef Workstation packages are now validated on Windows 10.

