<p align="center">
  <img src="docs/logo-outlined.png" alt="gentooinstall logo" width="176">
</p>

# gentooinstall

> **Note:** an unofficial project, not part of Gentoo, written with an AI coding assistant. [How it was made](HOW-IT-WAS-MADE.md)

A guided installer for Gentoo Linux, like Arch's `archinstall`. You answer a few questions in a menu, and it installs Gentoo the way the [AMD64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64) does, using prebuilt packages wherever it can.

Status: early. Tested in virtual machines and on one laptop.

## What you need

- An x86-64 (AMD64) PC with 64-bit UEFI firmware
- At least 2 GiB of RAM and a 20 GiB target disk (40 GiB for a desktop)
- A USB stick with the [Gentoo minimal install ISO](https://www.gentoo.org/downloads/)
- Internet: Ethernet, or Wi-Fi with WPA2
- A root shell on the live system

## Install

> [!WARNING]
> A whole-disk install erases everything on the disk you choose. To keep existing partitions, follow [Next to Windows](#next-to-windows) and select **Free space on the disk**. For a first install, use a virtual machine or a spare disk.

1. Boot the USB stick in UEFI mode.
2. Connect to the internet. Ethernet works on its own. For Wi-Fi, run `nmtui`.
3. Download the installer. To try the menus and print the planned commands without partitioning the disk, run it with `--dry-run`.

   ```sh
   git clone https://github.com/w0x7y/gentooinstall
   cd gentooinstall
   ./gentooinstall --dry-run
   ```

4. When you're ready to install, run `./gentooinstall` from the same folder. Use the arrow keys to move, Space to select, Enter to confirm, and Esc to go back. Answer every setting marked `[!]`. Review the partition layout and type the target disk name to confirm.
5. After the installer prepares the target disk, **Compile preview** shows which packages Portage can install as binaries and which it will build from source, with reasons. You can change package settings and check the plan again before installing the packages. A dry run skips this step.
6. At **Install complete**, choose **Reboot** and remove the USB stick as the machine restarts. If you kept Secure Boot on, write down the code from the install summary and enter it at the first boot, on the blue MokManager screen. After you log in, open `first-steps.txt` in your home folder.

![Installer menus for keyboard shortcuts, free-space installation, desktop and login choices, timezone selection, and package search](docs/demo.gif)

## What you can choose

- The whole disk, or its free space beside another system
- OpenRC or systemd
- ext4, xfs or btrfs with optional LUKS encryption. ext4 and xfs also support a separate `/home` partition
- Swap in compressed RAM, a swap file, or a swap file big enough to hibernate. Hibernation requires Secure Boot to be off
- systemd-boot, GRUB or Limine
- LUKS encryption requires systemd-boot or Limine. Keeping Secure Boot on requires systemd-boot
- A desktop: KDE Plasma, GNOME, Xfce, Cinnamon or Budgie
- Or a window manager: i3, Sway, Hyprland, niri, MangoWM, dwm or dwl
- Or no desktop at all
- A login screen: graphical, text (tuigreet), or none
- Flatpak with Flathub, for apps like Steam or Spotify without compiling
- Printing, fingerprint login, and the newest kernel for very new hardware
- On laptops with Intel or AMD graphics plus an NVIDIA GPU: `prime-run` to use the NVIDIA GPU for chosen apps, which powers off otherwise
- Extra packages, picked from a searchable list

Budgie, Hyprland, niri and MangoWM come from community overlays that Gentoo doesn't review, and they build from source.

## Next to Windows

1. If Windows uses BitLocker or device encryption, [find and save your recovery key](https://aka.ms/myrecoverykey) before starting. Changes to how Windows boots can trigger recovery even with Secure Boot on.
2. In Windows Disk Management, shrink the Windows partition on a GPT disk. Leave one contiguous block of at least 22,000 MB of unallocated space, or 42,000 MB for a desktop. Allow extra space for a separate `/home` partition (at least 10 GiB more) or hibernation (at least as much extra space as RAM).
3. In the installer, set **Install to** to **Free space on the disk**. The installer adds its own partitions, including a separate EFI system partition, and creates a UEFI boot entry for Gentoo. It preserves existing partitions. If Secure Boot is already on, select **Keep it on** with systemd-boot to keep using it.

Windows appears in the Gentoo boot menu, and the installer sets the hardware clock to local time for both systems. With BitLocker, choose **Windows Boot Manager** from the firmware boot menu (often F12, F11 or Esc at power-on) to reduce the chance of a recovery prompt.

## If something goes wrong

When a step fails, you can retry it, read the log, or open a shell to fix things.

After the installer saves its state and settings to the target disk, `./gentooinstall --resume` starts at the first unfinished step. An interruption during early partitioning or formatting can happen before the installer saves that state. If you rebooted, boot the live USB, reconnect to the internet, and clone the repository again before running `--resume`.

If the installed system stops booting, boot the live USB, download the installer again, and run `./gentooinstall --rescue`. It unlocks and mounts the system and opens a shell in it.

On btrfs, the installer sets up a hook that snapshots the root filesystem after `emerge --sync`. The snapshot excludes `/home`. In the installed system or the rescue shell, run `rollback` as root to list snapshots. Run `rollback NAME` to use the selected snapshot on the next boot.

Everything it runs is logged in `/tmp/gentooinstall/`, and copied to `/var/log/gentooinstall/` on the new system. Passwords never appear in the logs.

To report a bug, [open an issue](https://github.com/w0x7y/gentooinstall/issues/new?template=bug_report.yml) and attach `install.log`. To get it off the live system before a reboot, copy it to a second USB stick:

```sh
lsblk                      # find the stick, like sdb1
mount /dev/sdb1 /mnt; cp -r /tmp/gentooinstall /mnt/; umount /mnt
```

Please report problems here, not to Gentoo.

## Options

| Option | What it does |
|---|---|
| `--resume` | Continue an install from the state saved on the target disk |
| `--rescue` | Unlock and mount an installed system and open a shell in it, to fix it or roll back |
| `--dry-run` | Ask the questions, then only print what it would do |
| `--explain` | Explain each step as it runs |
| `--no-tui` | Plain text prompts instead of menus |

`./gentooinstall --help` lists them all, including unattended installs with `--config`, `--secrets` and `--yes`.

## Development

Contributions are welcome, including ones made with AI help. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get started, [SPEC.md](SPEC.md) for what the installer does, and [ARCHITECTURE.md](ARCHITECTURE.md) for how the code fits together.

```sh
tests/bootstrap.sh   # once: downloads shellcheck and bats
tests/run.sh         # runs ShellCheck and Bats
```

The separate [QEMU VM test suite](tests/vm/README.md) runs a full install and boots the installed system.

## License

MIT, see [LICENSE](LICENSE).
