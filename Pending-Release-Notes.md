## Security Updates

### OpenSSL 1.0.2w

https://www.openssl.org/news/secadv/20200909.txt

```
Changes between 1.0.2v and 1.0.2w [9 Sep 2020]
  *) Due to the Raccoon attack static "DH" ciphersuites have been moved to the
     "weak-ssl-ciphers" list. Support for the "weak-ssl-ciphers" is not compiled
     in by default. Support can be added by configuring OpenSSL at compile time
     with the "enable-weak-ssl-ciphers" option.
     This is not recommended.
     (CVE-2020-1968)
     [Matt Caswell]
  *) As a response to the Raccoon attack (CVE-2020-1968) the option
     SSL_OP_SINGLE_ECDH_USE has been made the default and mandaotry (i.e. you
     cannnot turn it off). This means that ephemeral ECDH secrets are never
     reused across TLS connections. While Raccoon only affects DH (not ECDH)
     this change has been made as a precautionary measure.
     [Matt Caswell]
```

## New Features
-
## Improvements
-
## Bug Fixes
-
## Backward Incompatibilities
-
