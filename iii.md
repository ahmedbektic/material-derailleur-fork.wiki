```
That dpkg status of rc (removed, config-only) explains it — the actual kernel image/initrd for 6.17.0-19 were cleaned up by Ubuntu's automatic old-kernel retention policy (it only keeps the 2 most recent + current), which is also why it's missing from the GRUB menu entirely. The /lib/modules/ directory I saw earlier was a leftover, not a bootable kernel.

So the available GRUB entries are only 7.0.0-38 (current, broken) and 7.0.0-31 (one point release older, same major version). Two paths forward, in order of trying:

1. Cheapest — test if 7.0.0-31 is also broken (zero reinstall needed):
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-31-generic"
sudo reboot
This is a one-time next-boot only (not a permanent default) — if it doesn't help, it'll fall back to 7.0.0-38 on the following reboot automatically. My hypothesis is this is a major-version-7 kernel issue broadly, so I'd guess this still has the bug, but it costs nothing to check since the kernel's already present.

2. If that doesn't fix it — check whether 6.17.0-19 can be reinstalled:
ls /var/cache/apt/archives/ | grep 6.17.0-19
apt-cache policy linux-image-6.17.0-19-generic
First checks for a locally cached .deb (no network needed), second checks if it's still fetchable from your configured apt repos.

Want to try step 1 first? Reply with the result once it reboots back up and I'll retest connectivity.
```