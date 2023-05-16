## Bug Fixes & Updates
- Chef Workstation now supports RHEL 7, 8, and 9.
- Fixed an issue where `chef env` would not handle the `--chef-license` flag correctly.
- Fixed an issue where `chef-run` would indicate a failure in YAML loading.
- Addressed warnings that would appear when `eval "$(chef shell-init ...)"` is run. 

### Test-Kitchen
- Fixed an issue in `kitchen-azurerm` that caused `az login` step to fail