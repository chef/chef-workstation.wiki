## Updated Components

### Chef Infra Client 17.4

Chef Infra Client has been updated from 17.3.48 to 17.4.38. This new release includes a large number of improvements to the Infra Client Compliance Phase, simplifies fetching secrets with the `secrets` helper, and improves a large number of built-in resources. For a complete list of everything new in this release see the [Chef Infra Client 17.4 Release Notes](https://docs.chef.io/release_notes_client/#whats-new-in-174)

### InSpec 4.41.2

Chef InSpec has been updated from 4.38.9 to 4.41.2 with the following enhancements:

- Added support for Alibaba Cloud Linux 3 to the Chef InSpec service resource.
- Replaced the WMI command-line (WMIC) utility in the Chef InSpec security_identifier resource with Common Information Model (CIM) cmdlets as the WMIC utility will be deprecated soon.
- Adjusted the exit code to Normal when attempting to install a plugin that is already installed.
- New Open Policy Agent resources `opa_cli` and `opa_api`
- New `mongodb_session` resource
- The `mssql_session` resource now allows named connections by no longer forcing a port.
- The PostgreSQL resources (`postgres_session`, `postgres_conf`, `postgres_hba_conf`, and `postgres_ident_conf`) now work with Windows.
- Fixed a bug where the year in an expiration date was misinterpreted in waiver files
- Fixed range based filtering in filter tables
- Fixed an issue in the Chef InSpec apache_conf resource when the ServerRoot is not specified in the Apache configuration file.
- Fixed an issue when testing files with `chef exec` where the `--insecure` flag doesn't bypass SSL verification when downloading profiles over HTTPS.
- Fixed the `inspec --chef-license=accept` invocation to only show the license acceptance message and not show the InSpec CLI help command output.
- Fixed an error in the Chef InSpec `postgres_session` resource where the resource was unable to connect to a database.
- Fixed an error in the Chef InSpec apache_conf resource where it would overwrite any Apache configurations from the main Apache configuration file with configurations from any included configuration files.
- Fixed an error where the Chef InSpec `security_policy` resource returned a comma-separated string of local groups (rather than SIDs) instead of an array.
- Updated the git fetcher to handle profiles that have a default git branch that is not `master`.
- Fixed a regression related to processing tags in certain formats using the `--tags` CLI option.

### chef-run

The chef-run command for ad-hoc execution of Chef Infra Client on remote systems has been updated to support running on Solaris systems. chef-run can now remotely manage Linux, macOS, Windows, and Solaris systems with AIX support coming soon!

### Cookstyle 7.23

Cookstyle has been updated from 7.15.4 to 7.23 with an updated RuboCop engine for improved performance as well as 17 new autocorrecting Chef Infra Cops:

- Chef/Correctness/MetadataMalformedDepends
- Chef/Correctness/PowershellFileExists
- Chef/Deprecations/DependsOnChefNginxCookbook
- Chef/Deprecations/DependsOnChefReportingCookbook
- Chef/Deprecations/DependsOnOmnibusUpdaterCookbook
- Chef/Deprecations/DeprecatedSudoActions
- Chef/Modernize/ClassEvalActionClass
- Chef/Modernize/DependsOnChefVaultCookbook
- Chef/Modernize/DependsOnChocolateyCookbooks
- Chef/Modernize/DependsOnKernelModuleCookbook
- Chef/Modernize/DependsOnLocaleCookbook
- Chef/Modernize/DependsOnOpensslCookbook
- Chef/Modernize/DependsOnTimezoneLwrpCookbook
- Chef/Modernize/DependsOnWindowsFirewallCookbook
- Chef/Modernize/UnnecessaryDependsChef15
- Chef/Modernize/UseChefLanguageCloudHelpers
- Chef/Modernize/UseChefLanguageEnvHelpers

### Test Kitchen

- kitchen-hyperv 0.7.0 -> 0.8.0
- kitchen-vcenter 2.10.0 -> 20.10.2
- kitchen-vagrant 1.9.0 -> 1.10.0 
- kitchen-azurerm 1.7.0 -> 1.8.0

### Improved Performance in the chef CLI



