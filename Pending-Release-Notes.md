## Bug Fixes

- Resolves Ruby crashes that could occur when running `knife ssh` or `knife bootstrap`

## New Features

### Policyfile Improvements

#### Policyfile.rb metadata Helper

You can now use a new `metadata` helper in Policyfiles. This helper read's from a local cookbook's `metadata.rb` file instead of requiring the cookbook `name` and `path` be defined in the Policyfile.

Existing Policyfile:

```ruby
name "base"
run_list "base::default"
default_source :supermarket
cookbook "base", path: "."
```

Policyfile Using metadata Helper:

```ruby
metadata
run_list "base::default"
default_source :supermarket
```

#### Defined Policy Groups in Exports

The `chef export` command now includes a new `--policy_group` flag that allows you to define a Policy Group in the exported tarball.

### New Cookstyle Cops

Cookstyle has been updated from 7.13 to 7.15.1 with additional cops and an updated RuboCop engine.

#### RuboCop 1.18.3

The RuboCop engine that powers Cookstyle has been updated to 1.18.3. This new release improves autocorrection and resolves a large number of detection errors.

#### New Cops

Cookstyle now includes Chef InSpec specific Cops in the `InSpec/Deprecations` department. These new Chef InSpec cops help with the migration from InSpec `attributes` to `inputs`. We plan to add additional deprecation and correctness cops for InSpec in the future. If you have any ideas for InSpec cops you'd like to see added, please [request a new cop](https://github.com/chef/cookstyle/issues/new?assignees=&labels=Status%3A+Untriaged%2C+New+Cop+Proposal&template=NEW_COP_REQUEST.md).

##### InSpec/Deprecations/AttributeDefault

The `Chef/Deprecations/AttributeDefault` cop detects Chef InSpec profiles that pass the `default` option to `attribute` or `input` helpers instead of the newer `value` option.

`Enabled by default`: True

`Autocorrects`: True

##### InSpec/Deprecations/AttributeHelper

The `Chef/Deprecations/AttributeHelper` cop detects Chef InSpec profiles that use the deprecated `attribute` helper instead of the `input` helper.

`Enabled by default`: True

`Autocorrects`: True

##### Chef/Deprecations/PolicyfileCommunitySource

The `Chef/Deprecations/PolicyfileCommunitySource` cop detects Policyfile.rb files that set a `default_source` of `:community`. This source is deprecated and is an alias to the `:supermarket` source, which should be used instead.

`Enabled by default`: True

`Autocorrects`: True

### Test Kitchen Improvements

#### New default chef_infra Provisioner

We've renamed the existing `chef_zero` Test Kitchen provisioner to `chef_infra` to make it more clear that this is the preferred provisioner for testing Chef Infra cookbooks. If you have `kitchen.yml` configs using the existing `chef_zero` provisioner don't fear though because this change is fully backward compatible. We've also updated the default provisioner in Test Kitchen from `chef_solo` to `chef_infra` so you can now leave out the provisioner configuration and still get Chef Infra cookbook testing. Please note if you prefer to test with Chef Solo you will now need to explicitly set the provisioner to `chef_solo`.

#### Berkshelf / Policyfiles Update Automatically

We've changed Test Kitchen to automatically run a `berks update` or `chef update` before testing systems. This way you always test the latest cookbook code on your workstation. Previously, if you updated a cookbook you may have not been testing the latest changes. If you prefer to test an existing `Policyfile.lock` without updating it, you'll want to add `always_update_cookbooks false` to the provisioner section of your `kitchen.yml` file.

#### Specifying Policy Groups

A new `policy_group` config has been added to allow setting the Policy Group to test a cookbook with. This can be set in the provisioner block or within individual suites.

```yaml
suites:
  - name: default
    policy_group: production
    run_list:
      - recipe[base]
```

#### Attaching Elastic Network Interfaces in AWS

A new `elastic_network_interface_id` configuration option allows you to specify the Elastic Network Interface ID to attached to new AWS test instances.

```yaml
driver:
  name: ec2
  elastic_network_interface_id: eni-0545666738adeed14
```

### Ubuntu FIPS Support

Chef Workstation Ubuntu packages are now FIPS enabled for all your FedRAMP needs.