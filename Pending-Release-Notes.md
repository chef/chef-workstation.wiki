## Updated Components

### Chef Infra Client 17.6.18

Chef Infra Client has been updated from 17.4.38 to 17.6.18.

### InSpec 4.46.13

Chef InSpec has been updated from 4.41.20 to 4.46.13 with the following enhancements:

- Added `rocky` and `almalinux` Linux distributions to `service` resource.
- Added the ability to handle files without headers in the `csv` resource.
- Added the option to establish connection using a UNIX socket in the `postgres_session` resource.
- Fixed the --tags filter for dependent profiles.
- Fixed the --controls filter for dependent profiles.
- Fixed the `opa_cli` and `opa_api` resources so they are able to verify an empty result.

### Cookstyle 7.25.6

Cookstyle has been updated from 7.24.1 to 7.25.6. This new release includes an updated RuboCop engine to resolve edge cases and adds the `Chef/Correctness/MetadataMissingVersion` cop to detect cookbooks that don't have a version defined in the `metadata.rb` file.

### chef-vault

4.1.0 -> 4.1.4

### Test Kitchen

#### WinRM Certificate Authentication

Test Kitchen now supports certificate authentication with the WinRM transport. New WinRM transport configuration options `client_cert` and `client_key` control the certificate authentication behavior. See the [WinRM Transport Documentation](https://kitchen.ci/docs/transports/winrm/) for more information on this transport and these new configuration options. Thanks for adding this new capability [@gholtiii](https://github.com/gholtiii)!

### kitchen-vcenter 

2.10.2 -> 2.11.0

### Chef Workstation App

Splashscreen

## Security

## Packaginag

* Windows 11
* Windows 2022
* macOS 12
* Debian 11
* Ubuntu 16.04 (no longer EOL)