## New Features

### VMware vRealize Automation Test Kitchen Support

Chef Workstation now includes the updated `kitchen-vra` plugin to support VMware's vRealize Automation 8.0. For more information on using this new plugin in vRealize Automation environments check the [kitchen.ci kitchen-vra docs](https://kitchen.ci/docs/drivers/vra/).

### chef-run

The chef-run command for ad-hoc execution of Chef Infra Client on remote systems has been updated to support running on AIX systems. chef-run can now remotely manage Linux, macOS, Windows, Solaris, and AIX systems.

## Improvements

### Chef Infra Client 17.9.26

Updated Chef Infra Client from 17.9.18 to 17.9.26. This includes a fix for failures when running the homebrew_tap resource that were introduced in 17.9.18. See the [Chef Infra Client release notes](https://docs.chef.io/release_notes_client/) for a complete list of new features and updates.

### Cookstyle 7.31.1

Cookstyle has been updated from 7.26.1 to 7.31.1. This new release includes the latest RuboCop engine for improved cookbook issue detection and also includes several new and updated Chef Infra cops:

- New `Chef/Security/SshPrivateKey` cop detects plain text private key content used within cookbooks that should be stored securely.
- New `Chef/Correctness/InvalidNotificationResource` cop detects incorrect syntax in resource notifications.
- New `Chef/Correctness/InvalidCookbookName` cop detects cookbook names which contain a period.
- `Chef/Deprecated/CookbookDependsOnPoise` now detects the usage of the `poise-hoist` cookbook.
- `Chef/RedundantCode/UseCreateIfMissing` now examines the `path` property in resources to detect more problematic resources
- `Chef/RedundantCode/UseCreateIfMissing` now examines non-string values to detect more problematic resources

### Curl 7.81

The bundled version of the `curl` command line tool has been updated from 7.80 to 7.81. This new release includes a large number of bug fixes. See the [curl 7.81 changelog](https://curl.se/changes.html#7_81_0) for more information.

## Backward Incompatibilities

### Delivery CLI Removal

- CLI removed
- Chef Deprecations Updated
- Chef CLI updated to remove from generators

## Packaging

### Native Apple M1 Packages

Chef Workstation macOS packages are now being produced for both Intel and M1 (arm) architectures. The new M1 packages eliminate the need for Apple's Rosetta framework when using Chef Workstation. We have also seen significant performance improvements with 28% faster knife command runtime on MacBook Air systems.