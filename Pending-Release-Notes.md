# Performance Improvements

This release of Chef Workstation ships with several optimizations to our Ruby installation to improve the performance of loading the various commands bundled with Workstation. These improvements are particularly noticeable on non-SSD hosts and on Windows.

# Updated Components

## Chef Infra Client 15.6.10

Chef Infra Client has been updated 15.6.10, which includes multiple resource fixes and optimizations.

## Cookstyle 5.16

Cookstyle has been updated from 5.13 to 5.16 with 22 new cops, multiple improvements to existing cops, a new TargetChefVersion config option and expanded cop departments.

### TargetChefVersion Config

Cookstyle now includes a new top-level configuration option `TargetChefVersion`. This new configuration option works similar to RuboCop's `TargetRubyVersion` config option and allows you to specify a Chef Infra version that you want to target in your Cookstyle analysis. This prevents Cookstyle from autocorrecting cookbook code in a way that would make your cookbook incompatible with your desired Chef Infra Client version. It also makes it easier to perform staged upgrades of the Chef Infra Client by allowing you to step the `TargetChefVersion` one major version at a time.

Example .rubocop.yml config specifying a TargetChefVersion of 14.0:

```yaml
AllCops:
  TargetChefVersion: 14.0
```
### New ChefSharing and ChefRedundantCode Departments

The updated Cookstyle has two new Chef cop departments and moves a large number of existing cops into more appropriate departments. Our goal is to have clearly defined cop departments that can be enabled or disabled to detect particular conditions in your cookbooks. Cops in the new ChefSharing department are focused around sharing cookbooks internally or on the public Supermarket. This includes things like ensuring proper license strings and complete metadata. Cops in the ChefRedundantCode category detect and correct unnecessary cookbook code. Anything detected by ChefRedundantCode cops can be removed regardless of the Chef Infra Client release you run in your infrastructure, so these are always safe to run.

With the addition of these new departments, we've moved many cops out of the ChefCorrectness department. Going forward only cops that detect code that may fail a Chef Infra Client run or cause it to behave incorrectly will be included in this category. We hope that ChefCorrectness along with ChefDeprecations are used in most cookbook CI pipelines.

## kitchen-azurerm 0.15.0

kitchen-azurerm 0.14.9 -> 0.15.0
https://github.com/test-kitchen/kitchen-azurerm/blob/master/CHANGELOG.md

## kitchen-dokken 2.8.0 -> 2.8.1

Correct container env arg (env -> Env) to match driver config

## kitchen-google 2.0.0 -> 2.0.1

Updating google-api-client dependency to allow for v0.34

## knife-ec2 1.0.17 -> 1.0.21

Fix missing credential error for aws-profile #621 (dheerajd-msys)
Mask AWS access keys data from logs #622 (vsingh-msys)
Raises an error if password length is less than 8 chars #623 (kapilchouhan99)
 
## knife-google 4.2.0 -> 4.2.1

Updating google-api-client dependency to allow for v0.34

## knife-tidy 2.0.1 -> 2.0.6

Fix cookbook_version_from_path failing when the org is named "cookbooks" #106 (tas50)
Improve error message about search index being out of date #89 (jblaine)

## mixlib-install 3.11.21 -> 3.11.24

Properly identify Windows 2019 hosts
