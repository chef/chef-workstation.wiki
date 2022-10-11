## New Features
- Includes an [updated version](https://docs.chef.io/release_notes_habitat/#1.6.521) of Chef Habitat

## Improvements
- `test-kitchen` is updated to allow pattern-based [platform exclusions](https://github.com/test-kitchen/test-kitchen/pull/1828). Thanks [Annih](https://github.com/Annih)! 

## Bug Fixes
- `chef report ...` now works with a FIPS enabled Chef Infra Server when PKCS8 based authentication is in use.

### Test Kitchen
- Fix for an [issue](https://github.com/test-kitchen/kitchen-vagrant/issues/476) in `kitchen-vagrant` plugin that results in an incorrectly formatted `Vagrantfile`. Thanks [PowerKiKi](https://github.com/PowerKiKi)!
- Fix for an [issue](https://github.com/test-kitchen/kitchen-dokken/pull/262#issuecomment-1177232385) in `kitchen-dokken` plugin that causes an error if Docker's `config.json` is missing. Thanks [evandam](https://github.com/evandam)!