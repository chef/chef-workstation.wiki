## New Features

### New Generators for Compliance Phase
We have introduced support for compliance phase in the `chef generate` command. You can now create an InSpec `profile`, an `input` file, or a `waiver` file using the `chef generate profile`, `chef generate input` or `chef generate waiver` commands. These files are created in the `compliance` subfolder within the cookbook folder in your repo.

### Kitchen.ci Drivers Docs
The documentation for test-kitchen plugins has been updated in the [kitchen.ci](https://kitchen.ci/docs/drivers/) website. Users no longer need to look up driver documentation for separate plugins in GitHub.

## Improvements

### Test Kitchen Updates

- kitchen-vra no longer requires the version property to be set
- kitchen-azurerm now lets you define the zone of the vm

### Chef Infra Client 17.9.52
We updated Chef Infra Client from 17.9.26 to 17.9.52. See the [Chef Infra Client release notes](https://docs.chef.io/release_notes_client/#17.9.52) for a complete list of new features and updates.

### Chef CLI Updates

- The `chef push` command now supports `--profile` option

## Bug Fixes

- InSpec no longer fails when using the VMware transport
- The `chef report cookbooks` command now correctly processes options such as `-p`