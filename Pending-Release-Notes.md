## Two Important Regression Fixes:

- Test Kitchen now works with Policyfiles on Windows.
- Chef CLI commands with user input such as `chef exec` or license acceptance succeed.

## Notable Updates

- The Workstation menu bar application supports dark mode on macOS.
- The Workstation install size is now ~5% smaller! More improvements to come!

## New Components

### mdl

Chef Workstation includes the `mdl` gem for linting markdown.

## Updated Components

### Cookstyle

We updated Cookstyle to 5.10.13, which includes 11 new Chef cops for detecting deprecated code and refactoring some legacy Heavy Weight Resource Providers (HWRPs).

### Fauxhai-ng

We updated Fauxhai-ng to 7.5.1, which fixes missing `platform_family` data in the `opensuse-15` data file.

### Test Kitchen

We updated Test Kitchen has to 2.3.4, which includes more robust code for finding the Chef binary on Windows and also improves some logging messages.

### kitchen-inspec

We updated the kitchen-inspec plugin to 1.3.1, which allows relative paths in the GIT fetcher and resolves failures when using inputs.

## Security Updates

- libxslt / libxml2 (details to come)