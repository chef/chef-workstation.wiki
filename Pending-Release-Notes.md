## New Features

### VMware vRealize Automation Test Kitchen Support

Chef Workstation now includes the updated `kitchen-vra` plugin to support VMware's vRealize Automation 8.0. For more information on using this new plugin in vRealize Automation environments check the [kitchen.ci kitchen-vra docs](https://github.com/test-kitchen/kitchen-vra/).

## Improvements

### Cookstyle 7.30.3

Cookstyle has been updated from 7.26.1 to 7.30.3. This new release includes the latest RuboCop engine for improved cookbook issue detection and also includes several new and updated Chef Infra cops:

- New `Chef/Security/SshPrivateKey` cop detects plain text private key content used within cookbooks that should be stored securely.
- New `Chef/Correctness/InvalidNotificationResource` cop detects incorrect syntax in resource notifications.
- New `Chef/Correctness/InvalidCookbookName` cop detects cookbook names which contain a period.
- `Chef/Deprecated/CookbookDependsOnPoise` now detects the usage of the `poise-hoist` cookbook.
- `Chef/RedundantCode/UseCreateIfMissing` now examines the `path` property in resources to detect more problematic resources
- `Chef/RedundantCode/UseCreateIfMissing` now examines non-string values to detect more problematic resources

## Backward Incompatibilities

### Delivery CLI Removal

- CLI removed
- Chef Deprecations Updated
- Chef CLI updated to remove from generators

## Packaging

### Native Apple M1 Packages

### Curl 7.81