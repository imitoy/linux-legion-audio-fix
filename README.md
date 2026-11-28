# linux-legion-audio-fix
Arch Linux pacman repository: Legion laptop audio fix packages (linux kernel + aw88399 ACF firmware)

## Notice
The patches have been merged into Linux kernel 7.3 and since the official Arch [linux package](https://archlinux.org/packages/core/x86_64/linux/) upgraded to 7.3.

Please remove these packages after upgrading to 7.3 with:
```bash
sudo pacman -R linux-legion-audio-fix linux-legion-audio-fix-docs linux-legion-audio-fix-headers
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Still, you need to install `aw88399-acf-firmware` package until kernel 7.4+:

> The driver included in kernel 7.3 requests firmware under a different path and will not find the officially packaged files; therefore, on versions 7.3.x, manual firmware installation will be needed regardless.

## URLs
Patches: [nadimkobeissi/16iax10h-linux-sound-saga](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga)

Build script for patched linux kernel(archived, linux-legion-audio-fix): [imitoy/linux-PKGBUILD](https://github.com/imitoy/linux-PKGBUILD)

Firmware(aw88399-acf-firmware): [imitoy/aw88399_acf-PKGBUILD](https://github.com/imitoy/aw88399_acf-PKGBUILD)

## Instructions
1. Add this repository by editing `/etc/pacman.conf`:

```conf
[linux-legion-audio-fix]
SigLevel = Optional                                           # Required because no signature for now
Server = https://imitoy.github.io/linux-legion-audio-fix
```

2. Install pre-build packages.
```bash
sudo pacman -Syu aw88399-acf-firmware
```

3. Update grub config
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

4. Reboot.
```bash
sudo reboot
```
5. Choose linux-legion-audio-fix kernel in your grub menu.
