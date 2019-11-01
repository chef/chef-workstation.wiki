## Two Important Regression Fixes:

- Test Kitchen would fail when using Policyfiles on Windows.
- Chef CLI commands that required user input such as `chef exec` or license acceptance would fail.

## Notable Updates

- The Workstation menu bar application now supports darkmode on macOS
- The Workstation install size is now ~5% smaller with more improvements to come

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

### kitchen-inspec

The kitchen-inspec plugin has been updated to 1.3.1, which allows relative paths in the GIT fetcher and resolves failures when using inputs.

## Security Updates

- libxslt / libxml2 (details to come)