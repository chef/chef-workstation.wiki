Hey folks,

Today we released ChefDK 4.8. This includes updates to the latest tools to address security fixes. Give it a try!

## Updated Components

### Chef Infra Client

Chef Infra Client has been updated to 15.10.12 which includes updates to the `systemd_unit` resource, adds a new `arm?` helper, and includes various bug fixes. See the [Chef Infra Client 15.10 Release Notes ](https://docs.chef.io/release_notes/#whats-new-in-1510) for more details.

### InSpec

Chef InSpec has been updated to 4.18.108 which adds support for gem sources other than Rubygems.org and adds extended support to the `virtualization` resources. See the Release Notes[1](https://discourse.chef.io/t/chef-inspec-4-18-104-released/16904)[2](https://discourse.chef.io/t/chef-inspec-4-18-108-released/16998) for more details.

## Security Updates

### Git

The embedded git client has been updated to 2.26.2 to resolve [CVE-2019-1348](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-11008).

### Ruby

Ruby has been updated to 2.6.6 to resolve the following CVEs:

* [CVE-2020-10663](https://www.ruby-lang.org/en/news/2020/03/19/json-dos-cve-2020-10663/)
* [CVE-2020-10933](https://www.ruby-lang.org/en/news/2020/03/31/heap-exposure-in-socket-cve-2020-10933/)

Enjoy,
Tyler