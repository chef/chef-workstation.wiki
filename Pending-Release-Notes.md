# Improvements

## Chef CLI

The `chef shell-init` CLI command has been improved to not updated the `SHELL` env variable with the Chef Workstation path if it is already in the PATH variable.

We have also removed two of the legacy Chef Workflow (Delivery) commands in the chef-cli since Chef Workflow is EOL as of December 2020.
- `chef generate cookbook --workflow` will now warn that the `--workflow` flag is no longer supported and generate a cookbook without a Chef Workflow build-cookbook instead.
- `chef generate build-cookbook` will warn that build-cookbook generation is no longer supported and exit with an error.

## Chef Infra Client

Chef Infra Client has been updated from 16.12.3 to 16.13.16

## Cookstyle

Cookstyle has been updated from 7.10.0 to 7.10.1, which improves offense detection and autocorrelation in Ruby code.

## Fauxhai

The fauxhai engine used to mock 

    fauxhai-ng (8.7.1)
    fauxhai-ng (9.0.0)

## Chef InSpec

Chef InSpec has been updated from 4.29.3 to 4.36.4

## Test Kitchen

### Digital Ocean

The `kitchen-digitalocean` driver has been updated to remove support for legacy platform values that no longer exist on Digital Ocean: `CoreOS`, `Ubuntu17`, `CentOS6` and to add support for `RancherOS`. A new getting started guide has also been added to the Test Kitchen docs at https://kitchen.ci/docs/drivers/digitalocean/.

### Amazon AWS

The `kitchen-ec2` driver for Amazon AWS has been updated to support GP3 EBS volume types on instances and to properly cleanup EBS volumes on termination on RHEL-based platforms. Thanks for the GP3 fix [@bdwyertech](https://github.com/bdwyertech)!

# Platform Support

Ubuntu 16.04 packages will no longer be produced for Chef Workstation as Ubuntu 16.04 became EOL at the end of April 2021.