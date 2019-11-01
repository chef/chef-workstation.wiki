## Two critical regressions:

- Test Kitchen policyfiles provisioner failures
- Chef command failed with some commands that require user input such as license acceptance or `chef exec`

## Other Stuff
- Smaller install size: 5% size reduction
- workstation app now supports darkmode
- kitchen-inspec 1.2.0 -> 1.3.1
- test-kitchen 2.3.3 -> 2.3.4
- libxlst / libxml2 bumps

## New Components

### mdl

Chef Workstation now ships with the `mdl` gem for linting markdown.

## Updated Components

### Cookstyle

Cookstyle has been updated to 5.10.13, which includes 11 new Chef cops for detecting deprecated code and legacy Heavy Weight Resource Providers (HWRPs) that can be refactored.

### Fauxhai-ng

Fauxhai-ng has been updated to 7.5.1, which fixes missing `platform_family` data in the `opensuse-15` data file.

### Test Kitchen

Test Kitchen has been updated to 2.3.4, which includes more robust code for finding the Chef binary on Windows and also improves some logging messages.


