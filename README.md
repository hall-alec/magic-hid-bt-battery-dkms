# magic-hid-bt-battery-dkms

A DKMS package that rebuilds the Linux `hid-apple` and `hid-magicmouse`
drivers with battery-over-Bluetooth support for Apple's Magic Keyboard and
Magic Trackpad 2 / Magic Mouse 2. It's a stopgap for running these fixes on a
current kernel until they land in mainline.

Stock Linux only reports these devices' battery over USB; over Bluetooth the
`power_supply` sits at 0%. This package fixes that and adds honest
charging/discharging state.

## What's in the modules

The `.c`/`.h` files are the in-tree Linux HID drivers (from Linux v7.1.3,
`GPL-2.0`, original copyrights and SPDX headers intact) with these changes
applied:

- **hid-apple:** report Magic Keyboard battery over Bluetooth
  (workqueue-based fetch + enable the quirk on the BT entry).
  *— Alec Hall*
- **hid-magicmouse:** report Magic Trackpad 2 / Magic Mouse 2 battery over
  Bluetooth, and report charge status from the device's status byte.
  *— Alec Hall*
- **hid-magicmouse:** bound the `DOUBLE_REPORT_ID` recursion in
  `magicmouse_raw_event()` (a hardening fix; malicious devices could
  otherwise overflow the kernel stack).
  *— José Villaseñor Montfort* — see his patch:
  <https://lore.kernel.org/linux-input/20260715053526.574725-1-pepemontfort@gmail.com/>

The battery work has been submitted upstream to `linux-input`; that series is
the canonical version. This repo is just the packaged form of what I run day
to day.

## Install (DKMS, Arch / CachyOS)

Requires `dkms`, `linux-headers`, and the LLVM toolchain (`clang lld llvm`)
if your kernel is built with Clang (e.g. CachyOS).

```sh
sudo cp -r . /usr/src/hid-apple-mkbd-battery-1.1
sudo dkms add     -m hid-apple-mkbd-battery -v 1.1
sudo dkms build   -m hid-apple-mkbd-battery -v 1.1
sudo dkms install -m hid-apple-mkbd-battery -v 1.1
```

DKMS installs the modules to `/lib/modules/<kernel>/updates/dkms/`, which
overrides the stock modules without deleting them (fully reversible with
`sudo dkms remove -m hid-apple-mkbd-battery -v 1.1 --all`). Reconnect the
devices or reboot to load the patched drivers.

Tested on a Magic Keyboard 2021 and Magic Trackpad 2 over BlueZ (uhid),
kernel 7.1.3.

## License

`GPL-2.0-or-later`, same as the Linux kernel drivers this is derived from.
