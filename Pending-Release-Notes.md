## Security Updates

### Git

Git has been updated from 2.14.1 to 2.23.0. This brings the latest git workflows to our users who do not have it installed another way, as well as fixing:

* [CVE-2017-14867](https://www.cvedetails.com/cve/CVE-2017-14867/)

### Git for Windows

Git for Windows has been updated from 2.20.0 to 2.23.0. This includes the fix for:

* [CVE-2019-1211](https://portal.msrc.microsoft.com/en-US/security-guidance/advisory/CVE-2019-1211)

## New Software

### `kitchen-vcenter`

We now include the [`kitchen-vcenter`](https://github.com/chef/kitchen-vcenter) plugin for Test Kitchen. This is the official Chef Test Kitchen plugin for VMware REST API. This plugin gives Test Kitchen the ability to create, bootstrap, and test VMware vms.

### `knife-azure`

We now include the [`knife-azure`](https://github.com/chef/knife-azure) plugin for Knife. This plugin is used to create, delete, and enumerate Microsoft Azure resources to be managed by Chef.

### `knife-vcenter`

We now include the [`knife-azure`](https://github.com/chef/knife-vcenter) plugin for Knife. This is the official Chef Knife plugin for VMware REST API. This plugin gives knife the ability to create, bootstrap, and manage VMware vms.

## Software Updates

### `chef -v`

`chef -v` has been updated and should run much faster. Yay!

### Chef Infra Client

Chef Infra Client has been updated from 15.2 to 15.3 with updated resources, a new way to write streamlined custom resources, and updated platform support! See the [Chef Infra Client 15.3 Release Notes](https://docs.chef.io/release_notes.html#chef-infra-client-15-3) for a complete list of new and improved functionality.

### Chef InSpec

Chef InSpec has been updated from 4.10.4 to 4.16.0 with a new way to provide inputs, configuration for Postfix mail transfer agents, configuration for plugins and more. See the [Chef InSpec 4.16.0 Release Notes](https://discourse.chef.io/t/chef-inspec-4-16-0-released/15818)

### Chef Workstation App

Chef Workstation App has been updated with the following changes:

* Updated all dialog windows to match the Chef design.
* Removed the menu (file, edit, etc.) from Windows to match the style guide.
* Fixed the About Chef Workstation Page links (Package Details, License Agreement, and Release Notes).
* Fixed the update interval so it automatically notifies about new releases.
* Fixed the Switch to channel button.

### Cookstyle

Cookstyle has been updated from 5.1.19 to 5.5.7. This includes 15 new Chef cops and breaks the cops up into four more granular departments. This makes it easier to pick and choose which cops to scan for, and makes disabling groups of cops simpler. See the [Cookstyle 5.5 Release Notes)(https://discourse.chef.io/t/cookstyle-5-5-released-with-15-new-chef-cops/15878) for more information.

### Test Kitchen

Test Kitchen has been updated from 2.2.5 to 2.3.2 with the following changes:

* Add `keepalive_maxcount` setting for better control of ssh connection timeouts.
* Add `lifecycle_hooks` information to `kitchen diagnose` output.

### Train

Train has been updated from 2.1.19 to 3.0.3. In addition to bug fixes this removed WinRM functionality out of the core code and moved it to a `train-winrm` gem. This gem is already included in Chef Workstation so existing WinRM functionality should continue to work.
