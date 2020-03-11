## Updated Components

### Chef InSpec 4.18.100

Chef InSpec has been updated to 4.18.100 to fix the following bugs:

* We fixed a problem in which the sudo password would appear to be ignored even if provided.
* We resolved an issue in which profiles could not be fetched from an Automate server.
* The `release` property of the `platform` resource no longer breaks for Chef Habitat with Linux.

### Test Kitchen 2.4.0

Test Kitchen has been updated to 2.4.0. This adds support for passing the `CHEF_LICENSE` environment variable, used to accept the required EULA, from the host workstation to any created machines. Any environment variables on the host machine that start with `TKENV_` will also be passed to created machines with that prefix removed.

The base verifier was updated to support a `downloads` configuration which will download files from the created machines to the host machine after running verification. It expects a hash from locations on the created machine to locations on the host machine:
```
downloads:
  "/tmp/kitchen/nodes": "./test/fixtures"
```