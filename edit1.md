workernode3@oss04:~$ sudo dpkg -l | grep linux-image-6.17.0-19
rc  linux-image-6.17.0-19-generic                    6.17.0-19.19~24.04.2                     amd64        Signed kernel image generic
workernode3@oss04:~$ sudo awk -F"'" '/menuentry / {print $2}' /boot/grub/grub.cfg
Ubuntu
Ubuntu, with Linux 7.0.0-38-generic
Ubuntu, with Linux 7.0.0-38-generic (recovery mode)
Ubuntu, with Linux 7.0.0-31-generic
Ubuntu, with Linux 7.0.0-31-generic (recovery mode)
memtest86+
Memory test (memtest86+x64.efi, serial console)
UEFI Firmware Settings
