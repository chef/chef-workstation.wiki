## Updated Components

### Chef Infra Client 17.4

Chef Infra Client has been updated from 17.3.48 to 17.4.25. This new release includes a large number of improvements to the Infra Client Compliance Phase, simplifies fetching secrets with the `secrets` helper, and improves a large number of built-in resources. For a complete list of everything new in this release see the [Chef Infra Client 17.4 Release Notes](https://docs.chef.io/release_notes_client/#whats-new-in-174)

### InSpec 4.41.2

Chef InSpec has been updated from 4.38.9 to 4.41.2 with the following enhancements:

- New Open Policy Agent resources `opa_cli` and `opa_api`
- New `mongodb_session` resource
- The `mssql_session` resource now allows named connections by no longer forcing a port.
- The PostgreSQL resources (`postgres_session`, `postgres_conf`, `postgres_hba_conf`, and `postgres_ident_conf`) now work with Windows.
- Fixed a bug where the year in an expiration date was misinterpreted in waiver files

### chef-run

The chef-run command for ad-hoc execution of Chef Infra Client on remote systems has been updated to support running on Solaris systems. chef-run can now remotely manage Linux, macOS, Windows, and Solaris systems with AIX support coming soon!

### Cookstyle 7.20

Cookstyle has been updated from 7.15.4 to 7.20 with an updated RuboCop engine for improved performance as well as 16 new Chef Infra Cops.

#### Chef/Modernize/UseChefLanguageEnvHelpers

Chef Infra Client 15.5 and later include a large number of new helpers in the Chef Infra Language to simplify checking the system configuration in recipes and resources. These should be used when possible over more complex attributes or ENV var comparisons.

#### Chef/Modernize/UseChefLanguageCloudHelpers

Chef Infra Client 15.5 and later include cloud helpers to make detecting instances that run on public and private clouds easier.

#### Chef/Correctness/MetadataMalformedDepends

metadata.rb cookbook dependencies and version constraints should be comma-separated.

#### Chef/Correctness/PowershellFileExists:

Use Ruby's built-in `File.exist?('C:\somefile')` method instead of executing PowerShell's `Test-Path` cmdlet, which takes longer to load.

#### Chef/Deprecations/DeprecatedSudoActions

The `sudo` resource in the sudo cookbook 5.0 (2018) or Chef Infra Client 14 and later have replaced the existing `:install` and `:remove` actions with `:create` and `:delete` actions to better match other resources in Chef Infra.

#### Chef/Deprecations/DependsOnChefNginxCookbook

Don't depend on the deprecated `chef_nginx` cookbook that was replaced by the `nginx` cookbook. The legacy chef_nginx cookbook may not be compatible with newer Chef Infra Client releases.

#### Chef/Deprecations/DependsOnChefReportingCookbook:

Don't depend on the chef-reporting cookbook made obsolete by Chef Infra Client 11.6. This cookbook installs a gem that is not compatible with newer Chef Infra Client releases.

#### Chef/Deprecations/DependsOnOmnibusUpdaterCookbook

Don't depend on the EOL `omnibus_updater` cookbook. This cookbook no longer works with newer Chef Infra Client releases and has been replaced by with the more reliable `chef_client_updater` cookbook.

#### Chef/Modernize/UnnecessaryDependsChef15

Don't depend on cookbooks made obsolete by Chef Infra Client 15.0+. These community cookbooks contain resources that are now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnLocaleCookbook:

Don't depend on the locale cookbook made obsolete by Chef Infra Client 14.5. The locale resource is now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnTimezoneLwrpCookbook

Don't depend on the timezone_lwrp cookbook made obsolete by Chef Infra Client 14.6. The timezone resource is now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnWindowsFirewallCookbook:

Don't depend on the windows_firewall cookbook made obsolete by Chef Infra Client 14.7. The windows_firewall resource is now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnKernelModuleCookbook:

Don't depend on the kernel_module cookbook made obsolete by Chef Infra Client 14.3. The kernel_module resource is now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnChefVaultCookbook:

Don't depend on the chef-vault cookbook made obsolete by Chef Infra Client 16.0. The chef-vault gem and helpers are now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnChocolateyCookbooks:

Don't depend on the chocolatey_source or chocolatey_config cookbooks made obsolete by Chef Infra Client 14.3. The chocolatey_source and chocolatey_config resources are now included in Chef Infra Client itself.

#### Chef/Modernize/DependsOnOpensslCookbook:

Don't depend on the openssl cookbook which was made obsolete by Chef Infra Client 14.4. All openssl_* resources are now included directly in Chef Infra Client.

### Test Kitchen

- kitchen-hyperv 0.7.0 -> 0.8.0
- kitchen-vcenter 2.10.0 -> 20.10.2
- kitchen-vagrant 1.9.0 -> 1.10.0 
- kitchen-azurerm 1.7.0 -> 1.8.0

### Improved Performance in the chef CLI



