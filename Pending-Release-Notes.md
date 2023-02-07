## Updated Components
- Chef Infra Client has been updated from v17 to the Ruby 3.1 compatible v18.
- Chef InSpec has been updated from v4 to v5 as part of this release.

## Bug Fixes & Updates
- The “Chef Workstation App is damaged and can’t be opened” error seen on macOS Ventura is fixed
- Support for Debian 9 is deprecated.

### Test-Kitchen
- Updated `kitchen-dokken` to support a new `platform:` attribute. Thanks [nrocco](https://github.com/nrocco)!
- Updated `kitchen-dokken` to fix an issue where `kitchen login` fails if Docker is absent. Thanks [jmauro](https://github.com/jmauro)!
- Updated `kitchen-vra` to fix `catalog_name` based lookup & deprecate the outdated `subtenant_id` attribute
 