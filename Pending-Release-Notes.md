## Bug Fixes

* Fixed an issue with the MacOS Catalina (10.15) notarization process. In Chef Workstation 0.15.6 users were seeing errors (similar to `terminated by signal SIGKILL (Forced quit)`) trying to run `chef install` and other tools. This is caused by a missing entitlement in our notarized packages. The required entitlement has been added and users should no longer see this issue.

## Updated Components

* Updated `win32-service` from `2.1.4` to `2.1.5`. Removes deprecation warnings being output on Windows about the `ffi` gem. Thank you [@Dreweasland](https://github.com/Dreweasland) for this fix!

