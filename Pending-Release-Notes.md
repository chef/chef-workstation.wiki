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

    kitchen-digitalocean (0.11.2)
    kitchen-digitalocean (0.12.0)

    kitchen-ec2 (3.8.0)
    kitchen-ec2 (3.9.0)


- Requires Ubuntu 18.04+

# Platform Support

Ubuntu 16.04 packages will no longer be produced for Chef Workstation as Ubuntu 16.04 became EOL at the end of April 2021.