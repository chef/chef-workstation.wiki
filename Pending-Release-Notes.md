## Bug Fixes

- The Chef Workstation toolbar app now properly shows the installed version of Workstation
- Resolved failures running ChefSpec in GitHub actions when cookbooks using Berkshelf for depsolving
- Resolved ChefSpec failures on Windows

## Updated Components

### Knife

Knife has been updated to 17.2.38 with support for Curve25519 SSH key exchange.

### Test Kitchen

Test Kitchen has been updated to 2.12.0:

#### Bug Fixes

- Fixes failures running the `kitchen console` command caused by changes in Ruby's `pry` gem. Thanks for this fix [@jayaddison-collabora](https://github.com/jayaddison-collabora)!
- Continues even if SSH fails in a `lifecycle_hooks` if `skipable` is set to `true`. Thanks for this fix [@tarcinil](https://github.com/tarcinil)!

#### Slow Resource Report Support

Test Kitchen now supports Chef Infra Client 17.2's new slow resource report for displaying the slowest resources in a Chef Infra Client run. You can enable this report by setting the `slow_resource_report` configuration option in the `chef-zero` provisioner:

```
provisioner:
  name: chef_zero
  # set the configuration value to true to display the 10 slowest resources
  # or set it to the number of resources you'd like to display
  slow_resource_report true
```


