## Improvements
- Chef Workstation now includes `knife-vrealize`. This plugin is updated to work with VMware vRealize Automation (vRA) v8.

### Test Kitchen Updates
- `kitchen-ec2` plugin updated to include support for configuring IMDSv2. Thanks [bdwyertech](https://github.com/bdwyertech)!
- The state of readiness of a newly created Windows instance is now detected much faster by the `kitchen-ec2` plugin. Thanks [jakauppila](https://github.com/jakauppila)!
- `kitchen-inspec` plugin adds support for waivers.
- `kitchen-vcenter` plugin now lets you specify multiple network interfaces while creating a VM from a template. Earlier, only one network interface could be specified.

## Bug Fixes
- This release includes a fix for an [issue](https://github.com/berkshelf/berkshelf/issues/1857) in `berkshelf`. Thanks [inopinatus](https://github.com/inopinatus)!
- An [issue](https://github.com/chef/cookbook-omnifetch/issues/35) in `cookbook-omnifetch` is addressed so that cached cookbooks can now be used for chefspec testing. Thanks [karmix](https://github.com/karmix)!
- Couple of issues are resolved in the `kitchen-vra` plugin. These include the restored ability to specify vRA users that are not part of the default domain & allowing non-administrator vRA users to execute kitchen tests. Thanks [oshvarts](https://github.com/oshvarts) for the latter!
