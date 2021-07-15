## Bug Fixes

### Knife

- Resolved failures running `knife ssh` on hosts that require a pty with a new `--pty` flag that can be set.
- Resolved `knife bootstrap` of Windows nodes from Chef Workstation on Linux/macOS incorrectly setting the file cache config.
- Resolved `knife bootstrap` of Linux nodes from Chef Workstation on macOS creating a `/Users` directory.

## Updated Components

### Habitat

Habitat has been updated from 1.6.319 to 1.6.351 with updated internal libraries.

## Security

### Addressable

We've updated the addressable gem from 2.7 to 2.8 to resolve CVE-2021-32740.

### Ruby

We've upgraded Ruby from 3.0.1 to 3.0.2. This upgrade resolves bugs and also resolves the following CVEs:

- CVE-2021-31810
- CVE-2021-32066
- CVE-2021-31799

### Curl

We've updated the bundled curl CLI from 7.76 to 7.77 to resolve the following CVEs:

- CVE-2021-22901
- CVE-2021-22898
- CVE-2021-22897
