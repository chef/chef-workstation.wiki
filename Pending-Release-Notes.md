## Improvements

### Chef Infra Client 17.7.22

Chef Infra Client has been updated from 17.6.18 to 17.7.22 with improved secrets manager support for Azure Key Vault, improvements to agentless Chef Infra Client runs with Target Mode, and multiple updates resources. See the [Chef Infra Client 17.7.22 Release Notes](https://docs.chef.io/release_notes_client/?v=17.7.22) for more details.

### Test Kitchen

Test Kitchen has been updated from 3.1.0 to 3.1.1 with improved progress logging in the `ssh` transport. Thanks [@karmix](https://github.com/karmix)!

### Kitchen Dokken

The Test Kitchen plugin `kitchen-dokken` now includes colored output in the terminal to distinguish between multiple nodes converging at the same time.

### knife acl

The `knife acl` command now supports setting acls on `cookbook_artifacts` objects on the Chef Infra Server.

### Habitat 1.6.400

Habitat has been updated from 1.6.351 to 1.6.400 with many behind-the-scenes updates.

### Cookstyle 7.25.8

Cookstyle has been updates from 7.25.6 to 7.25.8 with many improvements to its code linting engine.