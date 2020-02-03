## Bug Fixes

* Fixed an issue with the MacOS Catalina (10.15) notarization process. In Chef Workstation 0.15.6 users were seeing errors (similar to `terminated by signal SIGKILL (Forced quit)`) trying to run `chef install` and other tools. This error is caused when `ffi` attempts to load native bindings into insecure memory which is disabled by default in MacOS Catalina. We [added an entitlement](https://github.com/chef/chef-workstation/pull/909) to allow this loading.

Apple [previously detailed](https://developer.apple.com/news/?id=12232019a) updates to the notarization process that takes effect on February 3rd, 2020. You can read about the notarization requirements and process [here](https://developer.apple.com/developer-id/).

## Updated Components

* Updated `win32-service` from `2.1.4` to `2.1.5`. Removes deprecation warnings being output on Windows about the `ffi` gem. Thank you [@Dreweasland](https://github.com/Dreweasland) for this fix!

