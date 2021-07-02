## Regression Fixes

- Resolves Ruby crashes that could occur when running `knife ssh` or `knife bootstrap`

## Updated Components

### Chef CLI 5.1

Chef CLI has been updated from 5.1.0 to 5.2.0

### CookStyle 7.14.2

Cookstyle has been updated from 7.13 to 7.14.2.

#### RuboCop 1.17

The RuboCop engine that powers Cookstyle has been updated to 1.17.0. This new release improves autocorrection and resolves a large number of detection errors.

#### InSpec Cops

Cookstyle now includes Chef InSpec specific Cops in the `InSpec/Deprecations` department. These new Chef InSpec cops help with the migration from InSpec `attributes` to `inputs`. We plan to add additional deprecation and correctness cops for InSpec in the future. If you have any ideas for InSpec cops you'd like to see added, please [request a new cop](https://github.com/chef/cookstyle/issues/new?assignees=&labels=Status%3A+Untriaged%2C+New+Cop+Proposal&template=NEW_COP_REQUEST.md).

##### InSpec/Deprecations/AttributeDefault

The `Chef/Deprecations/AttributeDefault` cop detects Chef InSpec profiles that pass the `default` option to `attribute` or `input` helpers instead of the newer `value` option.

`Enabled by default`: True

`Autocorrects`: False

##### InSpec/Deprecations/AttributeHelper

The `Chef/Deprecations/AttributeHelper` cop detects Chef InSpec profiles that use the deprecated `attribute` helper instead of the `input` helper.

`Enabled by default`: True

`Autocorrects`: False

## Packaging Improvements

### Native RHEL 8 Packages

Chef Workstation packages are now built specifically for RHEL 8. This resolves false-positive warnings from some compliance scanners that alert when an installed package includes the wrong 'el' release in the filename.

### Ubuntu FIPS Support

Chef Workstation Ubuntu packages are now FIPS enabled for all your FedRAMP needs.