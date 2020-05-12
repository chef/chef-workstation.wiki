## Major Version Change

Starting with this release, Chef Workstation is switching to a date-based versioning scheme. The major number represents the year, the minor number represents the month, and the patch number represents the build number. For example `20.5.111` would refer to the May 2020 release at build number 111.

We decided to switch to a date-based version because Chef Workstation is a collection of tools meant to be used by humans and not machines. Dates are easier to communicate about and reference, whereas SemVer is easier to convey API changes and backward-incompatible changes.

The Chef Workstation team introduced feature flags as a way of introducing new functionality or breaking changes alongside bundled tool updates. The Chef Workstation team will document feature flags in the release notes and Chef Workstation App tool.

This change gives us the ability to change human-centric tools more rapidly than strict adherence to SemVer allowed us to. We will not break major tool flows (except in the scope of a feature flag) but rather we want users to always stay up-to-date on the latest release and consume iterative updates to their tooling.

## Breaking Changes

### chef-sugar removal

Most of the helpers that chef-sugar introduced have been [included](https://docs.chef.io/release_notes/#cloud-helpers) in Chef Infra Client, and chef-sugar has stopped being included in Chef Infra Client. It should not be necessary to include the chef-sugar gem or cookbook on a node, therefore we stopped including it in Chef Workstation.

## Security Updates

### OpenSSL

OpenSSL was updated from 1.0.2u to 1.0.2v with the following message:

> *) Implemented coordinate blinding for the generic implementations of both
binary and prime elliptic curves to avoid leaking bits of the scalar and,
potentially, bug attacks. A group of security researchers and
cryptographers from academia and industry, listed below, reported a
successful cache timing attack in OpenSSL 1.0.2u against specific prime and
binary curves whose order or field length is close to a word boundary. They
also provided the fix. This attack does not fit the OpenSSL threat model
and so no CVE is assigned, but a fix is implemented nonetheless.
[Diego F. Aranha, Akira Takahashi, Mehdi Tibouchi, Yuval Yarom]

### Rake

Rake was updated from 12.3.2 to 13.0.1 to resolve [CVE-2020-8130](https://github.com/advisories/GHSA-jppv-gw3r-w3q8).

## Updated Components

### Chef Infra Client 16

Chef Infra Client has been updated to Chef 16 which adds tons of features while reducing size on disk by 30%. 

Additionally, `chef-run` and `chef` have been updated to add support for YAML based recipes introduced in Chef Infra Client 16. Users can specify a YAML recipe in the same way that they would normally specify a ruby recipe (`chef run target chef_repo/recipes/my_recipe.yml`, `chef install`, etc.).

See the [Chef Infra Client 16 Release Notes ](https://docs.chef.io/release_notes/#whats-new-in-160) for more details.

### Cookstyle 6.4

Cookstyle has been updated from 6.3.4 to 6.4.4. This new release includes an updated RuboCop engine which includes a large number of autocorrection improvements and bug fixes. It also enables a `ChefModernize/FoodcriticComments`, encouraging users to migrate off Foodcritic, as well as documenting the target Chef version for each cop.

### knife-acl removal

The knife-acl plugin was moved into Chef Infra Client 16 and a separate plugin is no longer needed.

### Ohai 16

Ohai has been updated from 15.9.1 to 16.1.1. This adds new plugins for reading selinux, interrupts, and IPC information. It also updates the filesystem2, azure metadata, NIC, and DMI plugins.

### Ruby 2.7

Chef Workstation's ruby installation has been updated from Ruby 2.6 to Ruby 2.7, which includes many features available for use in resources and libraries.

See https://medium.com/rubyinside/whats-new-in-ruby-2-7-79c98b265502 for details on many of the new features.

<!--
### Test Kitchen Plugins

#### 

### Knife Plugins

#### Knife Azure 3.0

Knife Azure has been updated from 2.0.17 to 3.0.0. This update adds support for Ruby 2.7 and Chef Infra Client 16.
-->

## Windows 10 Packages

Chef Workstation packages are now created for Windows 10! See the [Workstation Downloads Page](https://downloads.chef.io/chef-workstation) for a complete list of platforms we produce packages for.

## Updates to Homebrew Cask

We moved Chef Workstation out of our custom tap and into the [core](https://github.com/Homebrew/homebrew-cask/pull/81618) homebrew casks. If you use Homebrew to keep your Chef Workstation version updated you will need to run the following:

```
brew update
brew cask uninstall chef-workstation
brew cask install chef-workstation
```

The `uninstall` command removes chef-workstation installed from our custom tap (previously installed with `brew cask install chef/chef/chef-workstation`) which allows the following `install` command to install it from the list of core homebrew casks.




