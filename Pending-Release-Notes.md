## Updated Components

### Chef Inspec

Chef Inspec has been updated to 4.18.97 to fix an issue in which custom resources in resource packs could not be created.

### knife-ec2

knife-ec2 has been updated to 1.0.32 to fix a [regression](https://github.com/chef/knife-ec2/pull/640) in profile support. Using profiles with `knife ec2 server create` is working correctly again.

### Markdown Lint

Markdown Lint has been updated to 0.9.0. This release adds support for nested code blocks as well as block quoted list items. Thank you [@jaymzh](https://github.com/jaymzh)!

## Reverted Components

### Chef InSpec

Chef InSpec has been reverted to 4.18.51 to fix some escaped defects. We are currently working on a fix and will update to the latest version of Chef InSpec as soon as the fixes are released.
