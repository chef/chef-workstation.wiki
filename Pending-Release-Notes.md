Chef 15.4.45 -> 15.5.15

chef-apply 0.4.6 -> 0.4.9

## cookstyle 

The Cookstyle cookbook linter has been updated from 5.10 to 5.12, which includes 14 new Chef cops for detecting deprecated and outdated cookbook code. This release also updates the underlying RuboCop engine used by Cookstyle which includes a large number of bug fixes that better detect violations and prevent false positives.

This new release also allows you to use `cookstyle` specific comments in your cookbook code to enable or disable cops instead of the standard `rubocop` comments. We think that it will be easier to understand the cops that you intend to control if you use `cookstyle` comments. You can continue to use the existing `rubocop` comments, if you prefer them, since both types of comments will be honored by Cookstyle.

Rubocop comment to disable a cop:

```ruby
'node.normal[:foo] # rubocop: disable ChefCorrectness/Bar'
```

Cookstyle comment to disable a cop:

```ruby
'node.normal[:foo] # cookstyle: disable ChefCorrectness/Bar'
```

## foodcritic

Foodcritic has been updated from 16.1.1 to 16.2.0. This release includes a fix for detecting incorrect notification actions and ships with updated Chef Infra Client Metadata. Keep in mind that Foodcritic is no longer being actively developed and users should migrate to Cookstyle instead.

## Chef InSpec

Chef InSpec has been updated from 4.18.0 to 4.18.39. This release includes a large number of bug fixes to resources:

- The `service` resource now includes a `startname` property for Windows and systemd services
- The `nginx` resource now includes parsing support for wildcard, dot prefix, and regex
- The `iis_app_pool` resource now handles empty app pools
- The `filesystem` resource now supports devices with very long names
- The `apt` better handles URIs and supports repos with an `arch`
- The `oracledb_session` has received multiple fixes to make it work better

kitchen-vcenter 2.5.2 -> 2.6.0

knife-vcenter 2.0.8 ->  2.1.0

knife-vsphere 4.0.5 -> 4.0.7

## Performance Improvements

This release of Chef Workstation ships with several optimizations to our Ruby installation that improve the performance of the included commands, especially on Windows systems. Expect to see more here in future releases.

## Smaller Installation Size

We've continued to optimize Chef Workstation to reduce the install size. Chef Workstation 0.12 has ~5% fewer files than the 0.11 release. Stay tuned for further optimizations of our install footprint in the coming months.


