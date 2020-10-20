## Security Updates

Ruby has been updated to 2.7.2, which includes a fix for [CVE-2020-25613](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2020-25613).

## Improvements

Install time on Windows reduced by 2/3!

### Chef Workstation Powershell Shortcut

We removed the administrator requirement from the PowerShell shortcut added to the Desktop on install. Users who desire this existing functionality should right-click and `Run as administrator` on this shortcut.

### Chef Infra Client

Chef Infra Client has been updated from 16.5.77 to 16.6.14. This release adds support for Microsoft's `pwsh` (commonly known as PowerShell Core) in addition to its previous support for `PowerShell`. The [powershell_script](https://docs.chef.io/resources/powershell_script/) resource includes a new `interpreter` property that accepts either `powershell` or `pwsh`, the `powershell_out` and `powershell_exec` custom resource helpers have been updated with a new argument that accepts either `:pwsh` or `:powershell`, and the `powershell_exec` helper now supports the 32-bit version of Windows.

This release also improves the Target Mode feature by converting the majority of Ohai plugins to run remotely, adds a new [chef_client_config](https://docs.chef.io/resources/chef_client_config/) resource, and fixes various bugs.

### Cookstyle

Cookstyle has been updated from 6.19.5 to 6.20.2. This release improves run speed by 4.3%, updates the Rubocop version to 0.93.1, and fixes various bugs. It also adds 3 new cops and disables the `Style/NumericPredicate` cop by default.

### Kitchen EC2

The `kitchen-ec2` gem has been updated from 3.7.2 to 3.8.0. This release allows multiple IP addresses to be specified when creating a security group and fixes a bug when creating spot instances.
