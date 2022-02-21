## New Features

### New Generators for Compliance Phase
We have introduced support for compliance phase in the `chef generate` command. You can now create an Inspec `profile`, an `input` file, or a `waiver` file using the `chef generate <profile | input | waiver>` command. These files are created in the `compliance` subfolder within the cookbook folder in your repo.

### Kitchen.ci Drivers Docs
The documentation for test-kitchen plugins has been updated in the [kitchen.ci](https://kitchen.ci/docs/drivers/) website. Users no longer need to look up driver documentation for separate plugins in GitHub.

## Improvements

### Test Kitchen Updates

- kitchen-vra no longer requires the version property to be set
- kitchen-azurerm now lets you define the zone of the vm

## Bug Fixes

- Chef Infra Client 17.9.26 -> 17.9.42
- InSpec no longer fails when using the VMware transport