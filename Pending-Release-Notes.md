## Security Updates

### OpenSSL 1.0.2w

https://www.openssl.org/news/secadv/20200909.txt

```
Changes between 1.0.2v and 1.0.2w [9 Sep 2020]
  *) Due to the Raccoon attack static "DH" cipher suites have been moved to the
     "weak-ssl-ciphers" list. Support for the "weak-ssl-ciphers" is not compiled
     in by default. Support can be added by configuring OpenSSL at compile time
     with the "enable-weak-ssl-ciphers" option.
     This is not recommended.
     (CVE-2020-1968)
     [Matt Caswell]
  *) As a response to the Raccoon attack (CVE-2020-1968) the option
     SSL_OP_SINGLE_ECDH_USE has been made the default and mandatory (i.e. you
     cannnot turn it off). This means that ephemeral ECDH secrets are never
     reused across TLS connections. While Raccoon only affects DH (not ECDH)
     this change has been made as a precautionary measure.
     [Matt Caswell]
```

### False Positive `chef.exe` Malware Detection

Recently we received reports that `chef.exe` was triggering users' anti-virus software. We confirmed that we are shipping the latest security patches that we can and are not shipping malware to users. This is a false positive and we submitted a report as such to Microsoft. They corrected their security definitions and are no longer marking `chef.exe` as malware. We also submitted a false positive report to McAfee but have yet to hear back from them.

## Improvements

### Cookstyle

Cookstyle has been updated from 6.16.10 to 6.17.7. This release includes 4 new cops to help identify more deprecations between Chef Infra Client 12 and 13. It also includes several minor performance and memory usage improvements to speed up Cookstyle scans.

### Chef InSpec

InSpec has been updated from 4.22.22 to 4.23.4. This release includes a `--no-diff` CLI option to suppress diff output for textual tests, a `--sort_results_by` CLI option to sort control output, and implements a sensitive mechanism to hide sensitive output.

### kitchen-dokken

The `kitchen-dokken` gem has been updated from 2.10.0 to 2.11.0. This release works with a newer Docker API and is Ruby 2.7 compatible.

### kitchen-inspec

The `kitchen-inspec` gem has been updated from 2.0.0 to 2.2.1. This release includes the ability to disable input caching in InSpec, as well as a fix for using the `junit` reporter under Test Kitchen.

### kitchen-vcenter

The `kitchen-vcenter` gem has been updated from 2.7.12 to 2.8.0. This release includes the ability to enable IP customization using DHCP.

## Performance Improvements

We made updates to `kitchen-azurerm` and various knife gems to autoload dependencies. This should reduce the startup time of these gems by not trying to load a gazillion files on program startup. If these performance improvements function well, we plan to continue rolling this autoloading pattern to more gems to continue performance improvements.

## Bug Fixes

### Test Kitchen

Test Kitchen has been updated from 2.6.0 to 2.7.1. This release fixes a bug when trying to use concurrency. Some plugins did not support concurrency and would raise an exception when run concurrently. Plugins now run concurrently by default and known non-concurrent ones are being marked as such. In this case, that plugin will run serially. For example, the InSpec verifier is not concurrent. If used with the AWS driver (for example) the machines would be created in parallel but verified serially. 
