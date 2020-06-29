## New Features
-
## Improvements
-
## Bug Fixes
-
## Backward Incompatibilities
-

## knife bootstrap

The `knife boostrap` command has been updated with several fixes and improvements

- knife bootstrap will now warn when bootstrapping a system using a validation key. Users should instead use validatorless bootstrapping with - knife bootstrap which generates node and client keys using the client key of the user bootstrapping the node. This method is far more secure as an org-wide validation key does not need to be distributed or rotated. Users can switch to validatorless bootstrapping by removing any validation_key entries in their config.rb (knife.rb) file.
- Resolved an error bootstrapping Linux nodes from Windows hosts
- Improved information messages during the bootstrap process
- Bootstrapping will now be done using a single SSH connection, improving bootstrap times on high latency network connection.

## chef CLI

The chef CLI's `chef generate cookbook` command has been updated to generate a more complete `chefignore` file.

## Platform Packages

- Debian 8 packages are no longer being produced as Debian 8 is now end-of-life.
- We now produce Windows 8 packages