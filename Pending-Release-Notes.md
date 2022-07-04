## Improvements
### Test Kitchen
- `test-kitchen` has been been updated so that sensitive data is masked in debug logs.
- `kitchen-dokken` plugin has been updated to read credentials from `config.json` when attempting to authenticate with registry. Thanks [evandam](https://github.com/evandam)!
## Bug Fixes
- `knife-tidy` has been updated to address an issue where `--keep-versions` flag would not account for node data. Thanks [ecottom](https://github.com/ecottom)!
## Backward Incompatibilities
- The reference to the default user gem path is now updated from `~/.chefdk` to `~/.chef-workstation`. This is done to avoid gem loading issues in MacOS. The backward incompatibility, if any, is relevant to a prior ChefDK installation (which is EOL) and not a Chef Workstation installation. 
