## Knife Fixes

- `knife bootstrap` with the `--forward-agent` no longer results in an error. Thanks for fixing this [@drbrain](https://github.com/drbrain)!
- `knife ssh` with the `--no-host-key-verify` option no longer shows a deprecation warning. Thanks for reporting this issue [@bipinbachhao-lilly](https://github.com/bipinbachhao-lilly)
- `knife ssh` with the `--ssh-password` option no longer results in an error. Thanks for reporting this issue [@evandam](https://github.com/evandam)

## Chef InSpec

Chef InSpec has been updated to 4.24.8 including the following improvements:

- An unset `HOME environment variable will not cause execution failures
- You can use wildcards in `platform-name` and `release` in InSpec profiles
- The support for arrays in the `WMI` resource, so it can return multiple objects
- The `package` resource on Windows properly escapes package names
- The `grub_conf` resource succeeds even if without a `menuentry` in the grub config
- Loaded plugins won't try to re-load themselves

## Cookstyle

   cookstyle (7.2.1)
    cookstyle (7.3.11)

## Kitchen-dokken

    kitchen-dokken (2.11.1)
    kitchen-dokken (2.11.2)

## Chef Workstation App

The Chef Workstation menubar app now includes links in the menu bar to the Chef Web Docs site as well as Learn Chef, making it easier to find documentation for Chef products. We've also updated the release notes links to display release notes on the Chef Web Docs site to improve the text formatting.