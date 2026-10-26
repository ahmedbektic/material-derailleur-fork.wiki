```
sudo apt update
sudo apt install linux-image-6.17.0-19-generic
sudo update-grub

Then confirm the GRUB entry now exists:
awk -F"'" '/menuentry / {print $2}' /boot/grub/grub.cfg | grep 6.17.0-19

Then boot into it (one-time, safe — falls back automatically if anything goes wrong):
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 6.17.0-19-generic"
sudo reboot
```