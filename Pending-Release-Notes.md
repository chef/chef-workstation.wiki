### Knife Bootstrapping Without Sudo

The `knife boostrap` command now supports elevating privileges on systems without `sudo` by using the `su` command instead. Use the new `--su-user` and `--su-password` flags to specify credentials for `su`.

### Alma Linux Support

Chef Infra Client and Chef Workstation now support [Alma Linux](https://almalinux.org/), a new open-source RHEL fork produced by the CloudLinux team.

Chef Infra Client 16.10 and later now maps the `alma-linux` `platform` to the `rhel` `platform_family` value.

In Chef Workstation we've also added support for testing cookbooks on Alma Linux with new [Alma Linux 8 Vagrant Images](https://app.vagrantup.com/bento/boxes/almalinux-8) for use in Test Kitchen on VirtualBox, Parallels, and VMware. You can use these images today in Test Kitchen by specifying this new box in your config as follows:

```yaml
platforms:
  - name: almalinux-8
```
