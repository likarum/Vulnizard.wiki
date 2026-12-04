# Keeping a machine clean

> From version 0.3.11.

Vulnizard judges everything a machine reports as installed, whether something still uses it or not. Remove the packages that earlier releases left behind: at the next delivery they leave the inventory, and their entries close by themselves.

## Leftover packages

Whether something still uses an installed package cannot be read without privilege, so the collector reports all of them.

A machine upgraded from release to release keeps what nothing removes:

- libraries whose package changed name with their ABI (`libssl1.1` beside `libssl3`);
- headers of kernels long gone.

These packages no longer receive fixes, stay loadable, and each raises its own entries. Removing them is the fix. Debian and Ubuntu have the tools for it, and none of them runs by itself for what earlier releases left.

## Packages that nothing needs any more

`apt autoremove --purge` removes the dependencies installed automatically that nothing depends on, old kernels and their headers included.

```bash
apt autoremove --purge
```

`unattended-upgrades` does it at each run when you set it up:

1. Open `/etc/apt/apt.conf.d/50unattended-upgrades`, the file the package installs. Both lines below are there, commented out (`//`).
2. Uncomment them and set them to `"true"`.

   ```
   Unattended-Upgrade::Remove-Unused-Dependencies "true";
   Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";   // already the default
   ```

3. Check what is in force.

   ```bash
   apt-config dump | grep Remove-Unused
   ```

The package of the collector suggests this setting at its first installation when it is not set.

## Packages that no repository provides any more

`apt list '~o'` lists the packages that are in no configured repository: what earlier releases left, and what was installed from a file.

1. List them.

   ```bash
   apt list '~o'
   ```

2. Read the list. **The collector itself is in it** when it was installed from its `.deb`. Purging it keeps the key of the machine: install the package again and it delivers as before.
3. Purge what you do not keep. The release notes of Debian ask to do it after each upgrade of release, with `apt purge '~o'`.

## Packages that are still held

`apt rdepends --installed <package>` names what keeps an old package.

```bash
apt rdepends --installed <package>
```

- Another leftover goes with it.
- A program still in use is to upgrade or replace first.
