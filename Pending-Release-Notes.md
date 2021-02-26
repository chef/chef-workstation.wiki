## Improved Upgrade Behavior

Chef Workstation packages on Linux will now upgrade existing ChefDK installations. This matches the existing behavior on Windows and macOS systems.

## Improved Git Client

The embedded git client in Chef Workstation has been updated to 2.30.1. This new release includes improvements to `git diff` functionality as well as a large number of bug fixes.

## Test Kitchen

## Smaller Package Size

In order to further reduce the Chef Workstation installation size, we've removed the `yard` package from Chef Workstation. This package was never documented as being included in Chef Workstation and isn't required for any Chef product workflows.

- kitchen-dokken 2.12.0
- kitchen-inspec with regression fix
- inspec 4.26.13
- kitchen-azurerm 1.5.3