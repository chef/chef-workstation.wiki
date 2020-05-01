Hey folks,

Today we released ChefDK 3.14. This includes updates to the latest tools to address security fixes. It is also the last release in the ChefDK 3 major version release line, per our [N-1](TODO) support policy. We recommend existing users migrate to Chef Workstation.

## Updated Components

### Chef Infra Client

Chef Infra Client has been updated to 14.15.6 with several resource improvements, new platform support, and security updates. See the [Chef Infra Client 14.15 Release Notes ](https://discourse.chef.io/t/chef-infra-client-14-15-6-released/16900) for more details.

## Security Updates

### Git

The embedded git client has been updated to 2.26.2 to resolve [CVE-2019-1348](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-11008).

### Ruby

Ruby has been updated to 2.5.8 to resolve the following CVEs:

* [CVE-2020-10663](https://www.ruby-lang.org/en/news/2020/03/19/json-dos-cve-2020-10663/)
* [CVE-2020-10933](https://www.ruby-lang.org/en/news/2020/03/31/heap-exposure-in-socket-cve-2020-10933/)

Enjoy,
Tyler