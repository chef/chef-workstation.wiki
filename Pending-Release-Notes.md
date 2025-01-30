Release Date: 5 February, 2025.
## Bug Fixes
- Knife bug
## Components
### Knife
- Updated Knife from v18.6.2 to v18.6.13.
### Chef Habitat
- Updated Habitat from v1.6.1041 to v1.6.1243. See the [Habitat release notes](https://docs.chef.io/release_notes_habitat/#1.6.1243) for more information.
## Improvements
Replaced `Kernel.open` with `File.open` and `IO.read` with `File.read` to improve security and mitigate vulnerabilities.

## Security
 Updated expat from v2.5.0 to v2.6.4 to resolve the following CVEs:
 * [CVE-2023-52425](https://www.cvedetails.com/cve/CVE-2023-52425/)
 * [CVE-2023-52426](https://www.cvedetails.com/cve/CVE-2023-52426/)
 * [CVE-2024-45492](https://www.cvedetails.com/cve/CVE-2024-45492/)
