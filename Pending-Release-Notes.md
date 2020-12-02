## Breaking Changes

### Foodcritic Removal

In Sept 2019 we announced the deprecation of Foodcritic in favor of our Cookstyle cookbook linting tool. In this release of Chef Workstation we will no longer bundle the Foodcritic utility. Since the deprecation of Foodcritic we've added over 200 Chef Infra-specific rules to Cookstyle, far surpassing the functionality of Foodcritic. Running the Foodcritic command will now result in an error message pointing the user to Cookstyle instead.

### Stove Removal

We've removed the Stove binary, which was included in Chef Workstation, but not added to the default path. The main historical advantage of `stove` over `knife supermarket share` was the pruning of files from the artifacts that were uploaded to Supermarket such as test files. This functionality was added to the `knife supermarket share` command so `stove` is no longer necessary for uploading artifacts. 

### Red Hat 6 EOL

Red Hat 6 / CentOS 6 became end-of-life November 30th, 2020 so we have removed platform support for RHEL 6 from our build matrix and will no longer publish packages. If you require Chef Workstation on a RHEL platform you'll need to upgrade to Red Hat or CentOS 7/8.

See Red Hat's [6.0 End of Maintenance Phase FAQ page](https://access.redhat.com/articles/4665701) for additional details.

## Windows Bootstrap Improvements

We've improved how Windows nodes are bootstrapped when using the `knife bootstrap` command. The `knife bootstrap` `--secret` flag is now respected on Windows hosts, allowing for the proper setup of nodes to use encrypted data bags. Thanks for reporting this issue [@AMC-7](https://github.com/AMC-7)! Additionally, during the bootstrap we now force connections to use TLS 1.2, preventing failures on Windows 2012-2016. Thanks for this improvement [@TimothyTitan](https://github.com/TimothyTitan)!

## Updated Components

###  Chef Infra Client 

Chef Infra Client has been updated from 16.6 to 16.7. This new release includes significant performance improvements to Windows resources as well as extensive bug fixes throughout the codebase.

### Habitat 

Habitat has been updated from 1.6.56 to 1.6.181 with a large number of studio and supervisor improvements.

### git

The bundled git client has been updated from 2.28 to 2.29.2. See the [git 2.29.0 release notes](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.29.0.txt) for the most significant new functionality introduced with this release of git.

### Test Kitchen

Test Kitchen has been updated from 2.7.2 to 2.8.0. This release improves how we execute commands on Windows hosts in order to avoid failures executing commands that are too long for the windows command line. Thanks for this fix [@ramereth](https://github.com/ramereth)!

### Kitchen Google

The Kitchen Google driver for Test Kitchen has been updated from 2.0.3 to 2.1.0. This release adds a new `network_ip` config for an IPv4 internal IP address to assign to the instance. If not specified, an unused internal IP is automatically assigned. Thanks [@eReGeBe](https://github.com/eReGeBe) for this new feature!

### Fauxhai 

Fauxhai has been updated from 8.4 to 8.6. Fauxhai provides mock Ohai system configuration data for use when writing ChefSpec unit tests. This release adds AIX 7.2 and macOS 11.0 platform data and deprecated the macOS 10.13 data.