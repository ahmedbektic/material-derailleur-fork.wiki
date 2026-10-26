```
# 1. Confirm the older kernel package is actually still installed (not just leftover modules)
dpkg -l | grep linux-image-6.17.0-19

# 2. List GRUB menu entries to find the exact index for that kernel
awk -F"'" '/menuentry / {print $2}' /boot/grub/grub.cfg
```