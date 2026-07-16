# Building, Usage and Troubleshooting

> **Beta software:** this is an experimental, reverse-engineered kernel driver.
> Use it at your own risk. It is provided "as is", without warranty; the authors
> and contributors accept no responsibility for problems or damage from its use.

## Install or update

```bash
git clone https://github.com/Syax89/SL4A_TouchScreen.git
cd SL4A_TouchScreen
sudo ./tools/install.sh
sudo reboot
```

The installer checks for `MSHW0231`, builds `spi-amd` and `spi-hid` with DKMS for
every installed kernel with an available build tree, removes obsolete
`sl4a-touch` DKMS versions, and enables `sl4a-touch.service` for boot. It
deliberately leaves active modules untouched: replacing the AMD SPI controller
while running can freeze the system. Reboot is required after every install or update.

The installer chooses the compiler required by the running kernel. Secure Boot
depends on the distribution's DKMS signing configuration. If the module is
rejected after reboot, enroll the distribution-managed DKMS signing key through
its documented MOK process.

## Uninstall

```bash
sudo ./tools/uninstall.sh
sudo reboot
```

The uninstaller removes the service and DKMS installation, but intentionally
leaves loaded modules active until reboot.

## Input devices

After a successful boot, the touchscreen normally appears as `spi 045E:0C19`
and the pen as `spi 045E:0C19 Stylus` under `/dev/input/eventN`.

## Development

Use a local build as a compile check:

```bash
make LLVM=1 -C /lib/modules/$(uname -r)/build M=$PWD/driver modules
```

Use `LLVM=1` only for a clang-built kernel. To test modified driver code, run
`sudo ./tools/install.sh` from the checkout and reboot. Do not use `rmmod`,
`insmod`, or a systemd restart to replace `spi-amd` on a live system.

`tools/rebuild_and_install.sh` is a compile check that synchronizes the service
file if necessary; it does not install or reload modules.

## Debugging and recovery

For a boot freeze or initialization failure, follow the opt-in trace procedure
in [`docs/DEBUGGING.md`](https://github.com/Syax89/SL4A_TouchScreen/blob/main/docs/DEBUGGING.md).
Start at trace level 1; level 2 logs every transfer and can flood the journal.

Do not use direct ACPI GPIO calls as a recovery method. A full reboot is the
only supported recovery after a controller freeze or a raw-mode test.

## Common issues

- **No touchscreen after install/update:** reboot, then inspect `systemctl status sl4a-touch`
  and `journalctl -b -k`.
- **Secure Boot rejects modules:** follow the distribution's DKMS/MOK enrollment
  procedure, then reboot.
- **`raw_mode=1` does not stream or leaves touch unusable:** this is expected for
  the experimental path; reboot and return to default `raw_mode=0`.
- **Service appears failed immediately after a kernel update:** this can occur
  when headers for the running kernel were removed. The loaded driver can keep
  running; reboot into the updated kernel and verify `dkms status`.
