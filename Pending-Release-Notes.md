## New Features
### Preview Feature
- The Chef Workstation App now includes a dashboard to help manage cookbooks. You can access the dashboard from the system tray menu. This is available on Windows and MacOS currently.

## Bug Fixes & Updates
- Chef Workstation now supports Ubuntu 18, 20 & 22. Support for Ubuntu 16 is deprecated.
- `chef export` command now works with chef-repos located in deep-nested directories on Windows.

### Test-Kitchen
- Test-Kitchen is updated to fetch relevant data and run fallback/cleanup actions on test failure. Thanks [brycekahle](https://github.com/brycekahle)!
- Test-Kitchen is updated to support `net-scp` 4.0 & `net-ssh` 7.0. Thanks [tas50](https://github.com/tas50)!
- `kitchen-dokken` plugin is updated to support `systemd` based containers. Thanks [drehammond](https://github.com/drewhammond)!
- `kitchen-ec2` is updated to support MacOS M1 & M2 EC2 instances. Thanks [tecracer-theinen](https://github.com/tecracer-theinen)!
- `kitchen-vagrant` is updated to specify an optional provider in the configuration, for use in auto-update and auto-prune commands.
- `kitchen-vra` is updated to align with the use of `domain` attribute in lieu of the older `tenant` attribute.
