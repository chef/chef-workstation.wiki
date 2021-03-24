## Improvements

### kitchen-dokken

We've improved how the Test Kitchen `dokken` driver handles Docker registries other than DockerHub. You should now be able to configure DockerHub mirrors without any requests being made to DockerHub. Thanks [@jaymzh](https://github.com/jaymzh)! We've also updated the `docker-api` gem, which powers the dokken driver to 2.1.0 adding support for running dokken again [Podman](https://podman.io/).

### kitchen-azurerm

The Test Kitchen `azurerm` driver has been updated to use unique instance names by default to avoid conflicts. Systems will now be named `tk-RANDOMVALUE` instead of just `vm`. Thanks [@jasonwbarnett](https://github.com/jasonwbarnett)!

### Cookstyle

Cookstyle has been updated from 7.8.0 to 7.9.0. This release includes an updated RuboCop engine with improved detection and autocorrection capabilities.

### Chef Infra Client

Chef Infra Client has been updated to 16.11, with minor bug fixes. See the [Chef Infra Client Release Notes](https://docs.chef.io/release_notes_client/) for more details.

### Chef InSpec

## Bug Fixes

- We resolved a failure running our embedded `curl` on macOS systems.
- The `chef-run` command has been updated to allow using symbols in resources defined on the command-line

## Security

### Git

The embedded `git` client in Workstation has been updated to 2.30.2 to resolve [CVE-2021-21300](https://nvd.nist.gov/vuln/detail/CVE-2021-21300)