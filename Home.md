```
echo -e "nameserver 1.1.1.1\nnameserver 8.8.8.8" | sudo tee /etc/resolv.conf
ping -c 3 cloudflare.com

run the DNS check above, and once it passes, continue straight into the persistent fix:

ls /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo mkdir -p /root/netplan-backup
sudo cp /etc/netplan/*.yaml /root/netplan-backup/
sudo mv /etc/netplan/*.yaml /root/netplan-backup/
sudo nano /etc/netplan/01-eno1.yaml
Contents (confirmed MAC 00:4e:01:c4:68:e5, target 10.60.63.2/24):
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: false
      addresses:
        - 10.60.63.2/24
      routes:
        - to: default
          via: 10.60.63.254
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
sudo chmod 600 /etc/netplan/01-eno1.yaml
sudo netplan try          # auto-reverts in 120s if you don't press Enter — press Enter once you confirm it still works
After accepting, clean up the manual steps from earlier (netplan/networkd now owns the interface):
sudo ip route del default via 10.60.63.254 dev eno1 2>/dev/null   # remove the manual route if netplan didn't already replace it
ip -brief addr show eno1     # should show only 10.60.63.2/24
ip route                      # should show default via 10.60.63.254
ping -c 3 cloudflare.com

Then the real test — reboot and confirm it survives:

sudo reboot
```